FOLLOW THE STAR - how to put it online

Keep these 3 files together in one folder:
  index.html             main page with the QR gift tag
  wise-men-journey.html  the interactive map
  music.mp3              background music for the map

The QR codes point to wherever the folder is hosted, so there is nothing to edit.
Fastest free option (about 1 minute, no coding):
  1. Go to https://app.netlify.com/drop
  2. Drag this whole folder onto the page.
  3. Open the address it gives you (e.g. https://something.netlify.app).
     The gift tag now shows a QR code that opens the map on any phone.

Other free hosts work the same way: GitHub Pages, Cloudflare Pages, Vercel, or your church/school website.

Using your own web address?
  Open index.html in a text editor, find:   var SHARE_URL = "";
  and put the full address of the map page between the quotes, e.g.
  var SHARE_URL = "https://www.mychurch.org/star/wise-men-journey.html";

Notes
  - Opened straight from your computer (double-clicking the file), the tag says
    "The QR code appears here once this folder is online". That's expected.
  - Phones only play music after a tap, so people tap "Music" on the map.
