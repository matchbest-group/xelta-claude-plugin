---
name: join-videos
description: Join, merge, combine or stitch 2 to 5 of the user's own video clips into one video with Xelta. Use when the user wants separate clips played back to back as a single file.
---

# Join videos with Xelta

1. Ask which clips to join and in what order, if that is not already clear. 2 to 5 clips, up to 100 MB each.
2. Before starting, tell the user the result is a 1920x1080 landscape MP4 at 30 fps with no transitions, and that vertical clips get black bars on the sides.
3. For each clip on the user's device, call `request_video_upload`, give them the link, wait until they say the upload is done, then call `get_uploaded_video` with the ticket_id. Clips that already have a public URL need no upload.
4. Call `stitch_videos` with the URLs in the agreed order.
5. If the response includes a `job_id` instead of a video link, call `stitch_videos` again with only that `job_id` until the link arrives. This does not start a new render.
6. Give the user the link to the finished video.

You cannot read or forward a chat attachment, so always use the upload link for local files.
