---
title: A 17-year-old FFmpeg default made our YouTube streams cost almost four times the CPU
date: 2026-12-27
tags: [ffmpeg, youtube, rtmp, bunryu]
image: images/rtmp-chunk-cover.jpg
imageAlt: 'A bar for 128-byte chunks at 7.8% CPU above a much shorter bar for 4096-byte chunks at 2.1%'
summary: FFmpeg sends RTMP to YouTube in 128-byte pieces. A small patch that raises this to 4096 cut the CPU of a copy output from 7.8% to 2.1% of a core.
draft: false
---

[Bunryu](https://github.com/live-miracles/bunryu) forwards one live stream to many destinations, with one FFmpeg process per destination. Most of them run with `-c copy`: nothing is re-encoded, so they should cost almost nothing.

During a live event in December 2026 we noticed that some cost far more than others. At the same 8 Mbps, each copy to YouTube used 3.4 to 3.8% of a CPU core, and a copy to another platform used 0.6%.

For one stream, nobody would care. But our big events have about 200 YouTube outputs, and at that rate they need about 7 cores just to copy bytes.

## The cause: 128 bytes at a time

RTMP cuts everything it sends into chunks. The default chunk size is 128 bytes, and either side can announce a larger one for the data it sends.

FFmpeg never announces a size on its own when it publishes. It starts at 128 and only changes if the server announces a size first, in which case FFmpeg copies it. Facebook and Instagram both announce 4096, so FFmpeg switches to 4096 there. YouTube announced nothing in our tests, so the whole stream went out in 128-byte chunks.

Each chunk costs FFmpeg two separate writes, one for the data and one for the small header before the next chunk. At 8 Mbps that is about 16,000 system calls per second.

![The same 4096 bytes of video sent as 32 chunks with 64 writes, or as one chunk with 2 writes](images/rtmp-chunk-writes.webp)

## The fix

We added one FFmpeg option, `-rtmp_chunk_size`. When it is set, FFmpeg announces that size at the start of the connection and keeps it:

```bash
ffmpeg -i <input> -c copy -f flv -rtmp_chunk_size 4096 rtmp://a.rtmp.youtube.com/live2/<key>
```

We sent the same 8 Mbps 1080p50 file to YouTube with each size:

| Chunk size    | CPU, % of one core | `sendto` calls in 15 s |
| ------------- | -----------------: | ---------------------: |
| 128 (default) |                7.8 |                239,391 |
| 4096          |                2.1 |                  9,521 |
| 65536         |                2.6 |                      – |

That is 3.7 times less CPU. A larger size than 4096 did not help. These are single runs on one development machine, but 20 outputs at once to a local server gave nearly the same result: 7.8% each before, 2.2% after. The frames received by a local test server were identical with every size.

In production, an 8 Mbps copy to YouTube went from 3.6% to 0.9% of a core. We moved to a different machine type at the same time, so part of that gain may come from the new machine.

## Why did it stay hidden for so long?

The behaviour is as old as RTMP publishing in FFmpeg. The [commit that added it](https://github.com/FFmpeg/FFmpeg/commit/6bf22e18d1), from December 2009, already starts at 128 bytes, copies the server's size, and writes each chunk in two parts. We don't know whether YouTube's servers have always behaved the way they do today.

We can only guess why it got so little attention, but these reasons seem likely:

- **Nothing breaks.** The stream is healthy and there is no error in any log.
- **Encoding hides it.** If FFmpeg is also encoding video, a few percent of a core disappears next to it.
- **Many servers hide it.** Where the server announces a larger size, FFmpeg follows and the problem is gone.
- **OBS doesn't have it.** OBS uses its own RTMP code, which [announces 4096 itself](https://github.com/obsproject/obs-studio/blob/master/plugins/obs-outputs/rtmp-stream.c).
- **There was no setting to try.** You could not find it by experimenting with FFmpeg's options.

We found it only because we run many copies side by side, and the dashboard shows the CPU of each one.

## We were not the first

When we searched, we found two projects that had written the same patch for their own copies of FFmpeg, both within the last few months:

- [uzulla](https://github.com/uzulla/WyzeCam3-thingino-to-youtube/pull/32) streams from a small camera to YouTube over RTMPS, the encrypted version of RTMP. There every tiny write is encrypted on its own, so the cost was bandwidth: 1.69 times the size of the media before the patch, and 1.08 times after.
- [turingvideo](https://github.com/turingvideo/FFmpeg-1/pull/28) proposed the same option in its FFmpeg fork; that pull request was closed without being merged.

As far as we could find, nobody had proposed it to FFmpeg itself, so [we did](https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls/27241). The pull request is open and has not been reviewed yet. By default nothing changes; you have to set the option.

## Check your own setup

Run FFmpeg with `-loglevel debug` and look for this line soon after it connects:

```text
New incoming chunk size = 4096
```

If the line never appears, your server announced no size and FFmpeg is sending 128-byte chunks. Be careful when sharing that log, because it can contain your stream key.

If you send one stream, or you encode video, you can ignore all this. If you forward many streams with `-c copy`, it is worth fixing. Until FFmpeg has the option, you can apply [our patch](https://github.com/live-miracles/bunryu/blob/master/scripts/ffmpeg/rtmp-chunk-size.patch) or use [our Linux build of FFmpeg 7.1.4](https://github.com/live-miracles/bunryu/releases/tag/ffmpeg-n7.1.4-7-gadcf20da26-bunryu1). A standard FFmpeg does not know the option and exits with an error.

## What is still open

- We have run the patched build in production for about a day, with four YouTube outputs. The event with 200 is still ahead of us.
- We carry our own FFmpeg build until the option is accepted, which is one more thing to maintain.

## Takeaways

- **Compare things that should cost the same.** 3.6% looks fine alone. Next to 0.6% it is a question.
- **"Copy" is not free.** Without encoding, how you write to the network is most of the work.
- **Send the fix upstream.** Three projects wrote the same patch within a few months.
