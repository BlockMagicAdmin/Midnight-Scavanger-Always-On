# Midnight-Scavanger-Always-On
Keeps the Midnight.gd Scavanger Mine always in a Start Session Configuration



Tested in Chrome and Firfox
Requires TamperMonkey Extension (tampermonkey.net)

1. Install Tampermonkey:
   → Go to https://www.tampermonkey.net/
   → Click "Download" for your browser (Chrome, Firefox, Edge, etc.)
   → Install the extension.
2. Open Tampermonkey Dashboard:
   → Click the Tampermonkey icon → "Dashboard"
3. Create New Script:
   → Click the "+" button or "Create a new script"
4. Paste This Entire Block:
   → Delete all default code
   → Paste everything from // ==UserScript== to the end
5. Edit Your Domain:
   → Find: @match        https://your-job-page.example.com/*
   → Replace with your real domain, e.g.:
   @match        https://app.mycompany.com/*
6. Save & Refresh:
   → Press Ctrl+S (or Cmd+S)
   → Refresh your job page (F5 or Ctrl+R)
7. Verify in Console (F12 → Console):
   → You should see:
   [RESTART] AUTO-RESTART ACTIVE – YOUR JOB IS SAFE
8. Done! It will auto-click "Start session" when needed.
   Optional: Change check speed (e.g., every 15 seconds):
   → Find: setInterval(check, 500);
   → Change 500 → 15000
   Troubleshooting:
   • Script not running? Check @match URL and refresh.
   • Wrong text? Edit START_TEXT = 'Start Session' if needed.
   • Still issues? Open Console (F12) and send logs.
   YOUR JOB WILL NEVER STOP AGAIN.
   ============================================== */
