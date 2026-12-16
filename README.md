# us-india-news-bot

This bot fetches US-India news, creates a vertical infographic, emails it, and can publish it as a 30-second Instagram Reel with embedded background music.

## Instagram setup

Create an Instagram Professional account connected to a Facebook Page and configure the Instagram Graph API. Add these GitHub Actions secrets:

- `INSTAGRAM_BUSINESS_ACCOUNT_ID`
- `INSTAGRAM_ACCESS_TOKEN`
- `CLOUDINARY_CLOUD_NAME`
- `CLOUDINARY_API_KEY`
- `CLOUDINARY_API_SECRET`
- Existing email and Gemini secrets remain required.

The bot uploads the generated MP4 to Cloudinary so Instagram's API can download it. The Reel contains the MP3 audio embedded in the video; Instagram's API cannot select a track from Instagram's music library on the bot's behalf.

To keep Instagram posting disabled, set `POST_TO_INSTAGRAM` to `false` in the workflow. The workflow currently enables it and uses `assets/background.mp3` as the royalty-free local music track.