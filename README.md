# YouTube Uploader

A single-page drag-and-drop uploader for your YouTube channel: drop a video and a thumbnail, fill in title / description / tags / visibility (or schedule it), and click Upload. It talks straight to the YouTube Data API from your browser. There's no server, and your files never touch anything but Google.

## One-time setup (about 10 minutes)

1. Go to <https://console.cloud.google.com/> and create a project (e.g. "YouTube Uploader").
2. **APIs & Services → Library**: search for **YouTube Data API v3** and click **Enable**.
3. **APIs & Services → OAuth consent screen** (Google Auth Platform):
   - User type: **External**. App name and support email: anything.
   - **Audience / Test users**: add the Google account that owns (or manages) your YouTube channel.
4. **APIs & Services → Credentials → Create credentials → OAuth client ID**:
   - Application type: **Web application**
   - Authorized JavaScript origins: `https://kevperry.github.io` (add `http://localhost:8080` too if you ever run it locally)
   - Copy the **Client ID**.

## Use it

Open **https://kevperry.github.io/youtube-uploader/**, paste the Client ID, click **Sign in with Google**, and choose your channel's account (or Brand Account).

The site is served by GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/`). The client ID is not stored in this repo; each browser keeps its own copy.

To run it locally instead: `python3 -m http.server 8080` in this folder, then open http://localhost:8080.

## Things to know

- **Uploads may be locked to Private.** YouTube locks videos uploaded through an *unverified* API project to private. To upload as public or unlisted, submit the free [YouTube API Services audit form](https://support.google.com/youtube/contact/yt_api_form). Until then, upload as Private and change visibility in Studio.
- **Custom thumbnails** only work if the channel is verified (phone-verified, done in Studio → Settings → Channel → Feature eligibility). A thumbnail must be JPG or PNG, under 2 MB, ideally 1280×720.
- **Quota**: the default quota is 10,000 units a day. An upload costs about 1,600 units and a thumbnail about 50, so you get about 6 uploads a day. You can request more quota in the Cloud Console.
- Keep the tab open until it says "Done". Large files upload directly from your computer, with progress shown.
