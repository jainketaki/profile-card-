# Ketaki Jain’s profile journal

Double-click [index.html](./index.html) to open the page in a modern browser. The HTML file contains the styles, scripts, illustrations, animated images and résumé. It can be submitted on its own. The original files in `assets/` and design examples in `references/` are for editing.

## Exploring the profile

The intro shows Ketaki’s name, her Software Engineer role and three skills — Design, React and SQL. A white flower blooms once and the picture flips to her avatar. Open the card at any time by clicking, tapping or pressing Enter or Space.

The journal has two equal pages that stay side by side.

- **Left page.** A single Ketaki flower drawn in code symbols sits above the “Say hi!” arrow and one row of six icons. The icons open GitHub, LinkedIn, email and the EarlyStampedeNet paper, or download a contact card and résumé.
- **Right page.** Field notes cover Ketaki’s name, location, availability and technical skills. “Means a flower” points back to her first name. “Hint hint” highlights Open to work. “Click to see” points to **Me off the clock**, which opens a board of five illustrated Polaroids.

The board covers coffee, baking, sketching, launching two products and earning Best Speaker at two Model United Nations conferences. Close it with the × button, Escape or a click outside. Focus returns to the hobbies button. Use Back or Escape to return to the intro.

## Saving contact details

Hover over the sprout icon or focus it with Tab to see **Take a seed — Download my contact card**. Selecting it downloads `Ketaki_Jain.vcf`. Open that file in a contacts app to save Ketaki’s name, title, email, LinkedIn and Instagram. It contains no phone number. The last icon downloads `Ketaki_Jain_Resume.pdf`.

## How it works

- **Layout and accessibility.** CSS Grid keeps the pages equal. The olive notes sit beside their targets and wrap to fit the available space. The Mumbai widget moves above the flower on tablets and above both pages on narrow portrait screens. Its date, time, temperature and conditions share one line. Keyboard focus has a yellow outline with an ink edge. Reduced motion uses still images and skips transitions. The native dialog keeps focus inside the board.
- **Flower.** JavaScript draws a curved green stem, one leaf and five overlapping petals on a hidden canvas. It samples colour and coverage in each grid cell, chooses a symbol, then paints it in JetBrains Mono on a second canvas. The drawing accounts for screen pixel density and skips redundant redraws.
- **Mumbai sky.** The clock uses the visitor’s device time converted to Asia/Kolkata. Open-Meteo supplies weather and daylight data. Sync applies the current day or night theme once. The manual toggle remains available. Browser storage remembers the theme and caches successful weather readings for ten minutes when permitted.
- **Offline use.** The profile, hobbies and downloads work locally. Google Fonts, live weather and external websites need internet access. If the weather request fails or exceeds six seconds, the widget offers a retry while the clock continues.
- **Embedded media.** The hobby GIFs are stored at the end of the HTML. Their image sources are assigned when the board first opens. Changing an original file in `assets/` does not update its embedded copy automatically.
