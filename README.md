# Piotr bot
Cloudflare Worker + Telegram + Gemini.

Deploy using Wrangler or Cloudflare Git integration. Set secrets TELEGRAM_TOKEN (rotated), GEMINI_API_KEY and WEBHOOK_SECRET (random 32+ alphanumeric characters). Register webhook by POST /setup with header X-Telegram-Bot-Api-Secret-Token equal to WEBHOOK_SECRET. Never put secrets in Git. Optional GEMINI_MODEL defaults to gemini-2.5-flash. Business replies are disabled unless BUSINESS_CHAT_IDS contains comma-separated permitted chat IDs. Connect the bot in Telegram separately. Inform participants before sending private messages to Gemini. No conversation history is stored. Test before enabling business replies.
