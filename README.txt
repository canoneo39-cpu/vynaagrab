VynaaKH V7 — Invitation Keys (Render backend update)
=====================================================
This is a COMPLETE replacement/merge package for the existing GitHub
canoneo39-cpu/vynaagrab repository and Render service vynaagrab. The old
VynaaGrab site and authorized download endpoints remain present. Do NOT
delete your existing service or any existing original media files.

The new Netlify entry page requires an invitation key before the member
application HTML is delivered by the Render server. No payment or separate
YouTube-player paywall is implemented. People can still watch YouTube on
its official site. The key is for general VynaaKH membership, not a fee
for YouTube content. Do not sell access to YouTube content or add per-video
gates. The original VynaaGrab root page and original download endpoints
remain public, separately from the member app.

1. PERSISTENT DATABASE (do this before enabling the member page)
- Create a PostgreSQL project in https://console.neon.tech/ or use an
  existing durable PostgreSQL service. Choose a suitable plan; free plans
  have usage limits and no uptime promise. Render's local free disk is
  ephemeral, and its free database may expire; do not store lifetime keys
  only on that disk. Choose the appropriate region.
- Click Connect in your new database console. Copy the PostgreSQL connection
  URI (postgresql://... with SSL enabled). This contains a private password:
  DO NOT send it to ChatGPT, put it in GitHub, or show it in screenshots.
- In Render > vynaagrab > Environment, add these TWO environment variables:
  LICENSE_DATABASE_URL = your actual PostgreSQL connection URI
  LICENSE_OWNER_PASSWORD = your unique strong password (24+ characters)
- Generate a strong password in your password manager. KEEP IT PRIVATE.
  Save the two variables. Do not alter any unrelated environment settings.
  Never set LICENSE_LOCAL_TEST on Render.

2. GITHUB + RENDER
- Extract VynaaKH_V7_Render_Update.zip.
- On GitHub open the EXISTING canoneo39-cpu/vynaagrab repository.
  Add file > Upload files > select ALL files FROM INSIDE the extracted
  folder to the repository root. Existing files with identical filenames
  should be replaced by the new versions; commit to main.
- Includes main.py, membership.py, admin.html, member-app.html, Dockerfile,
  requirements.txt, old VynaaGrab index.html, original demo assets and tests.
- The new Dockerfile includes the new member templates. Wait for Render
  Auto-Deploy or Manual Deploy > Deploy latest commit.
- Open https://vynaagrab.onrender.com/license/health .
  Expect {"status":"ok","membership":true}. If not, check Environment and
  Logs (never expose secrets). Old /health intentionally still reports
  old download API status.
- Open https://vynaagrab.onrender.com/license/admin .
  Enter your private OWNER PASSWORD, not a YouTube API key. The owner
  account itself has no expiry; its admin session lasts 8 hours.
- Create your OWN lifetime key (label "My owner device"; Lifetime). Copy
  and save it somewhere private. Key is shown once. Generate separate
  keys for other people, with chosen durations. Each key starts on first
  activation, binds to one browser storage identifier, and can be revoked,
  restored, renewed, or reset to a different browser by you.
- Renewal of an activated key restarts duration from renewal time; an
  unactivated one still starts on first use. Renewal and reset revoke
  existing sessions. Lost keys cannot be revealed; create a new one.
- Generate only keys for people who you authorize. No payment integration.

3. NETLIFY (ONLY AFTER backend and Owner login work)
- Extract VynaaKH_V7_Netlify.zip.
- Deploy the ENTIRE folder to your CURRENT VynaaKH site,
  https://vynaaaaa.netlify.app (or vinax.netlify.app if you also update
  that old site). The included Render CORS supports these two origins.
- Netlify's ZIP does NOT contain the private member app HTML; frontend
  retrieves it from the protected /license/app endpoint after activation.
  Reload online and reopen installed app to install V7 app shell.
- Enter the lifetime key from Step 2. Existing YouTube API key, saves,
  local media and other preferences are preserved on the same origin
  when browser storage is intact.
- Settings > Membership shows expiry and Sign out. Admin link opens the
  Render admin. An old deployment or a different, unupdated website
  will not be protected by V7; don't share old deploy URLs.

4. OFFLINE AND SECURITY
- New activation and first entry require internet. Online key validity
  is verified server-side at entry and every minute during use. Offline
  continuation is permitted only after a successful online verification,
  for at most 24 hours or until key expiry (whichever is sooner), using
  the device's clock. A revoked key on a disconnected device cannot be
  revoked immediately; it is enforced at the next online verification
  or lease end. After the lease ends, the app requires online validation.
- Original local media, MP4/MP3 offline export, Next/autoplay default 5
  seconds and settings remain. YouTube streaming still requires internet;
  no unauthorized downloading or playback bypass is provided. An already
  exported file or previously delivered app code cannot be remotely erased
  or made tamper-proof. Client-side offline expiry is not DRM.
- Key and session tokens are hashed in the server database. Owner password
  is only in Render's environment, not the repository. Owner session token
  is in the admin page memory; member session token is stored on that
  browser to keep it signed in (rolling 30-day server session, capped at
  license expiry). Same member key can re-activate after session timeout.
  One browser binding can be reset by Owner, but is not a hardware ID and
  cannot prevent a technical user duplicating browser storage.
- Never expose a database connection string or Owner password. Use a strong
  unique password and backups. Rate-limit is single-process/in-memory,
  intended for small invite-only use. Lifetime means no configured expiry,
  not a promise of perpetual hosting, database availability or backup.
- Existing V6 download integration is unchanged. It remains intended for
  authorized original or hosted media; the keys do NOT make previously
  blocked YouTube extraction work.

5. VERIFIED LOCALLY
- FastAPI integration against SQLite (explicit local test only): protected
  member HTML, owner auth, create timed/lifetime, activation, other browser
  rejection, renew, revoke/restore/reset, expiry, hashed keys, CORS.
- JavaScript syntax and package checks. Not yet deployed, not tested against
  production PostgreSQL, Android/iOS or real Netlify browser navigation.
- For developers: pip install -r requirements.txt; pip install httpx;
  python -m unittest -v test_membership. Do not use SQLite in production.
