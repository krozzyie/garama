GARAMA DICE

Open index.html in a modern browser. Keep index.html, styles.css and app.js in the same folder.

This is an independent front-end recreation inspired by the screenshots supplied in the conversation. Dice results are generated locally in the browser; sponsor profiles and online count are illustrative.


PARTNER UPDATE:
Both sponsor sidebars now show only KROZZYIE and link to https://www.tiktok.com/@westraayff.
The circular K is a temporary avatar placeholder. Re-upload the exact Krozzyie avatar image as a separate file to replace it.


UI CLEANUP:
Removed the Install App promo and the winning-chances link. Stabilized session ID and warning notice wrapping to prevent clipping/overflow.


MANUAL COUNTER UPDATE:
The +/-1 and +/-10 buttons now operate a separate signed manual calculator and never alter total dice rolls. Brainrot selector added for Garama and Madundung / Dragon Cannelloni. The two character image files were not present in the mounted assets for this edit, so stylized placeholders are used until the exact images are re-uploaded.


BRAINROT ASSET CORRECTION:
Garama and Madundung is one combined two-character brainrot and uses garama-madundung.png. Dragon Cannelloni uses the separately supplied dragon image in dragon-cannelloni.png. Both image assets have transparent backgrounds and are used in the selector and selected-character counter.


ANTI-BAN VISUAL PRIVACY MODE:
The Anti-Ban Mode switch blurs dice colors in the main dice area and in roll history while leaving the underlying random results and statistics unchanged. The switch preference is saved locally in the browser. This is a visual privacy feature only; it does not bypass platform moderation or guarantee account safety.


ANTI-BAN HOVER UPDATE:
In Anti-Ban Mode dice are blurred more strongly. Hovering a die reveals that die sharply and displays its color name in English beneath it (Orange, Purple, Green, Red, Yellow, Blue). This is visual-only and does not change the result.


COLOR UPDATE:
The six dice colors were increased in saturation and brightness: orange, purple, green, red, yellow, and blue.


AUCTION SECTION:
Added an AUCTION section with lot creation, starting bids, and +1 bid controls. This is a front-end prototype: lots and bids persist only in the same browser using localStorage and are not shared between visitors. A real public auction needs a backend, database, authentication, and server-side bid validation.


AUCTION ROULETTE UPDATE:
The admin panel includes START ROULETTE, enabled when at least two distinct nicknames are present. Every entry is an individual ticket with its own avatar; extra entries give that participant proportionally more chances. The roulette eliminates tickets one by one and displays the nickname/avatar of the last surviving ticket as winner. Entries are not deleted by the draw. This remains a browser-local prototype: it is not synchronized between visitors and has no secure admin authentication. A live multi-user raffle requires a backend, shared database, server-side admin login, and server-side draw validation.


AUCTION ROULETTE ANIMATION UPDATE:
Each elimination round now runs a seven-second suspense animation. A glowing highlight jumps randomly between entry cards and slows down as the seven seconds pass. At the end, one entry is selected for elimination and its avatar plus nickname are displayed full-screen for exactly one second before the card is marked eliminated. The process repeats until one entry remains as the winner. Each entry remains an individual ticket, so multiple entries give the player proportionally more chances.


AUCTION ADMIN / TIMER / RESIZE UPDATE:
- Admin panel launcher moved to a fixed button in the bottom-left corner.
- Added + and - controls in the auction header to resize the auction panel (75%-135%); size is remembered in this browser.
- Added an auction timer strip above the auction. In the admin panel, enable/disable the timer, set duration from 1 to 1440 minutes, start/resume, pause temporarily, or stop/reset it.
- Timer state is stored in this browser and countdown continues correctly across page reloads when it was running.
- All entries belonging to the same nickname now use the same generated avatar image, while each entry remains a separate ticket for the draw.
Note: this build remains browser-local. It does not provide a secure server-side admin account or synchronize settings/entries across different visitors or devices.
