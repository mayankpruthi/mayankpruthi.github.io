# Scaling Video Delivery: How CDNs Power HTTP Live Streaming (HLS)

At Wynk Music (Airtel), we served millions of concurrent audio and video streams to 80M+ registered users. The secret to doing this without melting our origin servers? CDN + HLS.

This post explains how HTTP Live Streaming works, how CDNs fit into the picture, and the architecture decisions that let us handle massive concurrent loads without buffering.

---

## The Problem with Streaming at Scale

Imagine 2 million users hit play on a trending song at 9 PM. Without a CDN:

```
2M requests → Origin Server → Transcoding → Storage → Response
                    💀 (dead)
```

A single origin can handle maybe 10K-50K concurrent connections. Beyond that, you need a fundamentally different approach.

The answer: **pre-process the content, chunk it, and serve it from the edge.**

---

## How HLS (HTTP Live Streaming) Works

HLS was designed by Apple but is now the dominant streaming protocol. The core idea is simple: **break media into small HTTP-downloadable chunks.**

```
Original Video File (2 hours, 4K)
        │
        ▼ (FFmpeg transcoding)
        │
        ├── 1080p/
        │   ├── segment_001.ts (6 seconds)
        │   ├── segment_002.ts (6 seconds)
        │   ├── segment_003.ts (6 seconds)
        │   └── ...
        │
        ├── 720p/
        │   ├── segment_001.ts
        │   ├── segment_002.ts
        │   └── ...
        │
        ├── 480p/
        │   ├── segment_001.ts
        │   └── ...
        │
        ├── 360p/
        │   └── ...
        │
        └── master.m3u8 (playlist pointing to all variants)
```

### The M3U8 Playlist (Master)

```m3u8
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080
1080p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2800000,RESOLUTION=1280x720
720p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1400000,RESOLUTION=854x480
480p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360
360p/playlist.m3u8
```

### The Variant Playlist (720p)

```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:6
#EXT-X-MEDIA-SEQUENCE:0
#EXTINF:6.0,
segment_000.ts
#EXTINF:6.0,
segment_001.ts
#EXTINF:6.0,
segment_002.ts
#EXTINF:5.5,
segment_003.ts
#EXT-X-ENDLIST
```

### How the Player Works

```
1. Player fetches: master.m3u8
2. Checks bandwidth → picks 720p
3. Fetches: 720p/playlist.m3u8
4. Downloads: segment_000.ts → plays
5. Downloads: segment_001.ts → buffers
6. Bandwidth drops? → switches to 480p mid-stream (adaptive bitrate)
```

This is why it's called "HTTP" Live Streaming — every segment is just a regular HTTP GET request. No special protocol, no persistent connection, no custom port. **Standard HTTP = CDN-cacheable.**

---

## The CDN Architecture for HLS

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER LAYER                                │
├─────────────────────────────────────────────────────────────────┤
│  [Mumbai User]     [Delhi User]    [Bangalore User]   [US User] │
│       │                 │                │                │      │
└───────┼─────────────────┼────────────────┼────────────────┼──────┘
        │                 │                │                │
        ▼                 ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────┐
│                     CDN EDGE LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐  │
│  │ Mumbai   │    │ Delhi    │    │Bangalore │    │ US East  │  │
│  │ Edge PoP │    │ Edge PoP │    │ Edge PoP │    │ Edge PoP │  │
│  │(cache hit│    │(cache hit│    │(cache hit│    │(cache hit│  │
│  │  ~95%)   │    │  ~95%)   │    │  ~95%)   │    │  ~90%)   │  │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘  │
│       │                │                │                │       │
└───────┼────────────────┼────────────────┼────────────────┼───────┘
        │ (cache miss)   │                │                │
        ▼                ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────┐
│                     CDN MID-TIER (Shield)                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────────┐         ┌──────────────────┐             │
│  │  India Shield    │         │  US Shield        │             │
│  │  (regional cache)│         │  (regional cache) │             │
│  └────────┬─────────┘         └────────┬─────────┘             │
│           │                             │                       │
└───────────┼─────────────────────────────┼───────────────────────┘
            │ (cache miss — rare)         │
            ▼                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                       ORIGIN LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐        │
│  │  S3 / Object Storage                                │        │
│  │  (all .ts segments + .m3u8 playlists)               │        │
│  │  Backed by: Transcoding Pipeline                    │        │
│  └─────────────────────────────────────────────────────┘        │
│                                                                  │
│  ┌─────────────────────────────────────────────────────┐        │
│  │  Transcoding Pipeline (FFmpeg cluster)              │        │
│  │  - Input: Raw upload                                │        │
│  │  - Output: 5+ bitrates × segment files              │        │
│  │  - Trigger: On upload or on-demand                  │        │
│  └─────────────────────────────────────────────────────┘        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## The Transcoding Pipeline

At Wynk, every uploaded song or video went through this pipeline:

```java
// Transcoding service - triggered on upload
@Service
public class TranscodingService {

    private static final List<TranscodeProfile> PROFILES = List.of(
        new TranscodeProfile("1080p", 1920, 1080, "5000k", "192k"),
        new TranscodeProfile("720p",  1280, 720,  "2800k", "128k"),
        new TranscodeProfile("480p",  854,  480,  "1400k", "128k"),
        new TranscodeProfile("360p",  640,  360,  "800k",  "96k"),
        new TranscodeProfile("audio", 0,    0,    "0",     "320k")  // audio-only
    );

    public void transcode(String inputKey) {
        String inputPath = s3Service.download(inputKey);

        for (TranscodeProfile profile : PROFILES) {
            String outputDir = String.format("/tmp/output/%s/%s", inputKey, profile.getName());

            // FFmpeg command for HLS output
            String command = String.format(
                "ffmpeg -i %s -vf scale=%d:%d -b:v %s -b:a %s " +
                "-hls_time 6 -hls_playlist_type vod " +
                "-hls_segment_filename '%s/segment_%%03d.ts' " +
                "%s/playlist.m3u8",
                inputPath,
                profile.getWidth(), profile.getHeight(),
                profile.getVideoBitrate(), profile.getAudioBitrate(),
                outputDir, outputDir
            );

            executeFFmpeg(command);

            // Upload segments to S3
            s3Service.uploadDirectory(outputDir,
                String.format("content/%s/%s/", inputKey, profile.getName()));
        }

        // Generate and upload master playlist
        String masterPlaylist = generateMasterPlaylist(inputKey, PROFILES);
        s3Service.upload(masterPlaylist,
            String.format("content/%s/master.m3u8", inputKey));

        // Invalidate CDN cache for this content (if re-transcode)
        cdnService.invalidate(String.format("/content/%s/*", inputKey));
    }
}
```

**Result:** Each piece of content existed in 5+ bitrate variants, pre-segmented, ready for CDN caching.

---

## CDN Configuration (CloudFront Example)

```yaml
# CloudFront distribution config (simplified)
Origins:
  - Id: S3MediaOrigin
    DomainName: wynk-media-bucket.s3.amazonaws.com
    S3OriginConfig:
      OriginAccessIdentity: origin-access-identity/cloudfront/XXXXX

CacheBehaviors:
  # .ts segments — long cache (content never changes)
  - PathPattern: "*.ts"
    TargetOriginId: S3MediaOrigin
    CachePolicyId: "max-cache-1-year"  # Cache-Control: max-age=31536000
    ViewerProtocolPolicy: https-only
    Compress: false  # Already compressed media

  # .m3u8 playlists — short cache (may update for live)
  - PathPattern: "*.m3u8"
    TargetOriginId: S3MediaOrigin
    CachePolicyId: "cache-5-seconds"  # For live; VOD can be longer
    ViewerProtocolPolicy: https-only

  # Default behavior
  - PathPattern: "*"
    TargetOriginId: S3MediaOrigin
    CachePolicyId: "cache-1-hour"
```

### Cache TTL Strategy

| File Type | Cache TTL | Why |
|-----------|-----------|-----|
| `.ts` segments | 1 year | Immutable. Same content hash = same file forever. |
| `.m3u8` (VOD) | 1 hour | Rarely changes, but allows for corrections. |
| `.m3u8` (Live) | 2-6 seconds | Updated every segment duration as new chunks appear. |
| `master.m3u8` | 1 hour | Bitrate variants don't change often. |

---

## Why This Scales

### The Math

```
2 million concurrent users watching a popular show
× 1 request every 6 seconds (per segment)
= 333,000 requests/second

Without CDN:
  333K req/s → Origin → 💀

With CDN (95% cache hit ratio):
  333K req/s × 5% miss = 16,650 req/s to origin
  333K req/s × 95% hit = served from edge (< 20ms latency)
```

The origin only serves ~17K req/s instead of 333K. And most of those misses are for the first request of each segment (which then gets cached for all subsequent requests).

### Why HLS + CDN is a Perfect Match

1. **Small files:** Each .ts segment is 2-10MB. Easy to cache, fast to transfer.
2. **Immutable content:** Segments never change. Cache forever.
3. **Standard HTTP:** No special protocol = works with any CDN.
4. **Adaptive:** Client picks quality based on their bandwidth. CDN caches all variants.
5. **No persistent connections:** Each segment is a new HTTP request. Stateless = scalable.

---

## Handling Live Streaming

For live streams, the architecture changes slightly:

```
┌────────────┐      ┌──────────────┐      ┌─────────────┐
│ Live Source │─────▶│ Media Server  │─────▶│ S3 + CDN    │
│ (Camera/   │ RTMP │ (Wowza/Nginx │ HLS  │             │
│  Encoder)  │      │  + FFmpeg)   │      │ segments    │
└────────────┘      └──────────────┘      │ uploaded    │
                                           │ every 6s    │
                                           └─────────────┘
```

The media server continuously:
1. Receives RTMP from the encoder
2. Transcodes to HLS segments in real-time
3. Updates the `.m3u8` playlist every 6 seconds
4. Pushes new segments to origin/S3

**The sliding window playlist for live:**

```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:6
#EXT-X-MEDIA-SEQUENCE:1247
#EXTINF:6.0,
segment_1247.ts
#EXTINF:6.0,
segment_1248.ts
#EXTINF:6.0,
segment_1249.ts
#EXTINF:6.0,
segment_1250.ts
#EXTINF:6.0,
segment_1251.ts
```

The playlist only shows the latest 5 segments (30 seconds of content). As new segments appear, old ones fall off. The CDN caches the playlist for 2-4 seconds so users pick up new segments quickly.

---

## Optimizations We Applied

### 1. Origin Shield (Reduce Origin Load Further)

```
Edge PoP (Mumbai) ──┐
Edge PoP (Delhi)  ──┼──▶ Shield (Mumbai) ──▶ Origin (S3)
Edge PoP (Pune)   ──┘

Instead of 50 edge PoPs each making cache-miss requests to origin,
ONE shield node aggregates misses per region.
```

This reduced our origin load by another 80%.

### 2. Predictive Pre-warming

```java
// When a user starts watching episode 1, pre-warm episode 2 on CDN
@Async
public void prewarmNextContent(String currentContentId) {
    String nextContentId = recommendationService.getNextLikelyContent(currentContentId);
    if (nextContentId != null) {
        // Fetch first 10 segments of next content through CDN (warms cache)
        for (int i = 0; i < 10; i++) {
            String url = String.format("https://cdn.wynk.in/content/%s/720p/segment_%03d.ts",
                nextContentId, i);
            httpClient.send(HttpRequest.newBuilder(URI.create(url)).HEAD().build(),
                HttpResponse.BodyHandlers.discarding());
        }
    }
}
```

### 3. Token-Based Access Control (Signed URLs)

```java
// Generate signed CloudFront URL (expires in 4 hours)
public String getSignedStreamUrl(String contentId, String userId) {
    String resourcePath = String.format("/content/%s/master.m3u8", contentId);

    // Check entitlement
    if (!subscriptionService.hasAccess(userId, contentId)) {
        throw new AccessDeniedException("Premium content");
    }

    Date expiration = Date.from(Instant.now().plus(Duration.ofHours(4)));

    return CloudFrontUrlSigner.getSignedURLWithCannedPolicy(
        "https://cdn.wynk.in" + resourcePath,
        CLOUDFRONT_KEY_PAIR_ID,
        PRIVATE_KEY,
        expiration
    );
}
```

### 4. Multi-CDN Strategy

```
┌────────────────────────────────────────────┐
│            DNS-Based Load Balancer          │
│         (Route 53 / Cloudflare DNS)        │
├────────────────────────────────────────────┤
│  Health check: CDN-A healthy? → route 70%  │
│  Health check: CDN-B healthy? → route 30%  │
│  If CDN-A down → 100% to CDN-B            │
└─────────┬──────────────────┬───────────────┘
          │                  │
          ▼                  ▼
    ┌──────────┐      ┌──────────┐
    │CloudFront│      │ Akamai   │
    │  (70%)   │      │  (30%)   │
    └──────────┘      └──────────┘
```

Never rely on a single CDN. We split traffic across two providers for redundancy and cost optimization.

---

## Performance Numbers

| Metric | Before CDN | After CDN |
|--------|-----------|-----------|
| Time to first byte (TTFB) | 200-800ms | 15-40ms |
| Buffer rate | 8% of sessions | < 0.5% |
| Origin requests | 100% | ~5% (95% cache hit) |
| Concurrent streams supported | ~50K | Millions |
| Cost per stream | High (origin compute) | ~$0.01/GB (CDN egress) |

---

## When to Use This Pattern

**Use CDN + HLS when:**
- Serving video/audio to more than a few thousand concurrent users
- Audience is geographically distributed
- You need adaptive bitrate (different quality for different networks)
- You need to scale without scaling origin infrastructure

**Consider alternatives when:**
- Ultra-low latency needed (< 3 seconds) → Use WebRTC or LL-HLS
- Interactive streaming (video calls) → WebRTC
- Small audience (< 100 viewers) → Direct streaming might be fine

---

## TL;DR

> HLS breaks video into small HTTP-cacheable chunks. CDNs cache those chunks at edge locations worldwide. The result: millions of concurrent viewers, sub-40ms latency, and your origin server barely notices.
>
> The key insight: **streaming is just a CDN problem once you pre-process the content.**

---

*Follow for more scaling deep dives from real production systems.*
