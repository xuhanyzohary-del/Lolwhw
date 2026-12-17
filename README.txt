DarkZyroxBot Website Edition - patched from your original upload

Files:
- index.js: original Express website/dashboard + Mineflayer bot, patched
- settings.json: server and movement settings
- logger.js
- package.json / package-lock.json

Server defaults:
  ChocoMC2026.aternos.me:22341
  Minecraft 1.20.1
  Offline username: DarkZyroxBot (change in settings.json)

Deploy:
  npm install
  npm start

Website:
  Uses PORT from hosting provider (defaults to 5000 locally).

Changes:
- Preserves the original website dashboard, logs and command console.
- Fixes dashboard Stop so it does not immediately reconnect.
- Reconnect is gated by botRunning and auto-reconnect settings.
- Shortens stalled-connection detection interval to 30 seconds.
- Enables circle walking and random jumping together (the old code skipped
  random jumping whenever circle walking was enabled).
- Adds movement and 60-second heartbeat logs.
- Turns off repetitive promotional chat messages by default.

Important:
- This cannot guarantee 24/7 availability. Your host may sleep/restart the web
  process, and Aternos/server rules may disconnect bots or stop the server.
- Reconnect will retry after a server/network disconnect, but it does not
  bypass whitelist, authentication, server AFK rules, bans, or hosting limits.
- Use only where you have permission to run a bot.
