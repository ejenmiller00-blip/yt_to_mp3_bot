# YouTube -> MP3 Telegram Bot (ready to deploy)

**Important security note:** This repository does NOT contain your bot token. Do NOT paste your token into files you share. Set it as an environment variable named `BOT_TOKEN` on your hosting provider.

## Files
- `bot.py` - main bot code (uses polling)
- `requirements.txt` - Python dependencies
- `start.sh` - small helper to run the bot locally
- `README.md` - this file

## How to use

1. **Get a bot token** from @BotFather in Telegram.
2. **Host the bot**:
   - Recommended providers: Render.com, Deta.space, or any VPS (Ubuntu).
   - If using Render: create a new Web Service, link your Git repo or upload the zip, set environment variable `BOT_TOKEN`.
3. **Install FFmpeg** on the host. On Ubuntu:
   ```bash
   sudo apt update
   sudo apt install -y ffmpeg
   ```
4. **Install Python dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
5. **Run**:
   ```bash
   export BOT_TOKEN="123456:ABC-DEF..."
   python bot.py
   ```
6. Send a YouTube link to your bot in Telegram — it will reply with an MP3 audio.

## Notes & Troubleshooting
- If the hosting disallows long-polling, consider using webhooks or deploy on a small VPS.
- If conversion fails for some videos (age-restricted/private), yt-dlp may require cookies or additional options.
- Keep your token secret. If you shared it accidentally, revoke it via @BotFather and create a new one.
