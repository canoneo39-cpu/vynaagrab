VynaaGrab — Full-stack standalone website
=========================================
A separate mobile-first Khmer/English downloader. One Render Web Service
serves the frontend and backend; no Netlify deployment, separate API URL,
or browser API key is required. The frontend uses same-origin API requests.

IMPORTANT — this is a ready-to-deploy project, not an already live service.
YouTube downloads must be explicitly permitted by YouTube/the platform
and the relevant rights holder. Public availability is not permission.
Do not enable extraction for content you lack authorization to retrieve.
No private videos, account cookies, proxies or access-control bypasses.
A public service cannot guarantee successful extraction of every video.

1. CREATE A REPOSITORY (PHONE FRIENDLY)
- Extract this ZIP. All deployment files are in the archive's root.
- Go to https://github.com/new and create a repository (vynaagrab).
  Private is recommended. On Android, use Chrome Desktop site if needed.
- Upload ALL extracted files (especially main.py, index.html, icon.svg,
  requirements.txt, Dockerfile, demo.mp4, demo.mp3) to the root, then
  commit. Do not upload the ZIP itself to GitHub.

2. DEPLOY TO RENDER
- Go to https://dashboard.render.com and log in with GitHub.
- New > Web Service > Git Provider > select the vynaagrab repository.
- Name: vynaagrab (or a unique name); branch: main; Language/Runtime: Docker.
- Root Directory: blank. Dockerfile Path: ./Dockerfile.
- Choose the Free instance type if available; see Render limits below.
- Health Check Path: /health.
- Click Deploy Web Service. Docker installs Python, FFmpeg, Node and yt-dlp.
  No separate build or start command is needed.
- Open the assigned https://YOUR-SERVICE.onrender.com address. The website
  appears directly. /health returns JSON and /docs shows API endpoints.
- Scroll to "Test MP4" or "Test MP3", then "Save to phone".
  These are original 3-second VynaaGrab sample files, NOT YouTube content.
  This demo works without an API key or an extraction allowlist.

3. ENABLE YOUR AUTHORIZED CONTENT (choose ONE or combine)
A. Recommended: Original MP4/MP3 files that you have permission to distribute.
   Use YouTube Studio's official Save to device for your own uploads.
   For small files, name each original exactly like its 11-character
   YouTube ID followed by .mp4 or .mp3, then put it in the GitHub repo root.
   The Dockerfile includes these media files at build time. Do not rename
   a file to an incorrect format; convert legally obtained sources with
   a normal media converter first. Private repository does not make
   files private when they are served by this public website.
   Use a dedicated file host for larger content, not GitHub.
B. For media on a host you control, set HOSTED_MEDIA_JSON in Render:
   {"VIDEO_ID_01":{"mp4":"https://YOUR-HOST.example/song.mp4","mp3":"https://YOUR-HOST.example/song.mp3"}}
   Replace the fake ID and sample URL. The server redirects to your hosted
   file; configure that host with Content-Disposition: attachment,
   Content-Type: video/mp4 or audio/mpeg, and CORS for this site if you want
   the in-browser progress and saved history. Otherwise use Open download URL.
C. Optional yt-dlp for content whose extraction is explicitly permitted:
   Render Environment Variables:
   AUTHORIZED_VIDEO_IDS = comma-separated approved video IDs
   ENABLE_YTDLP = true
   Both are required. Only allowlisted content will be processed.
   Do not use cookies or workarounds if YouTube blocks extraction.
   Render shared IPs, free-tier resource limits and YouTube access controls
   may prevent extraction. If extraction fails, use A or B instead.

Optional YOUTUBE_API_KEY (server-side only): enables official title, channel
and duration metadata for configured sources. Without it, preview shows the
video ID, thumbnail and available formats. Restrict the key to YouTube Data
API v3; don't share secrets in GitHub or your frontend.

4. USE THE SITE
- Paste a YouTube link or video ID and Check link.
- Choose MP4/MP3, confirm you have permission, click Download.
- Watch progress, then Save to phone or Preview. Saved media appears in
  My files (local IndexedDB), provided browser storage is available.
- Cancel, delete and export are available. Local history does not sync
  between devices and may be cleared by the browser. Keep a separate copy.
- Browser-saving limit: 100 MB; backend extraction default 75 MB, 15
  minutes, 90-second preparation timeout, one worker at a time.
- The website itself is served by the backend; it needs an internet
  connection. Files exported to your phone can play offline.

The website uses same-origin requests with built-in server. For existing
VynaaKH integration only, you can paste the assigned Render URL plus /download
into that app (the POST API remains compatible, and its origin is allowed).

Render Free instances have usage limits, can spin down when idle, and their
filesystem is ephemeral. Assets bundled into the Docker image are redeployed
from the Git repo. This is a hobby/demo implementation, not a production
public high-traffic or private file service. Add real authentication,
persistent object storage, rate limits and a paid service if needed.

LOCAL TEST (optional):
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
Open http://127.0.0.1:8000
pip install httpx
python -m unittest -v test_api

Tests verify API contract and real original demo bytes/attachments, validation,
allowed sources, hosted redirect, local originals and temporary file cleanup.
No live YouTube extraction or Render build/deployment has been verified.
