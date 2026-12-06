# Sports HQ

A mobile-first Progressive Web App starter for your personal Australian sports TV guide.

## What it does
- Shows a mobile-friendly Sports HQ launchpad.
- Includes your services: Foxtel Go Sports pack, Stan + Stan Sport, Disney+, Paramount+, and Australian free-to-air.
- The main button opens ChatGPT with a prepared request to research today's live sport in Sydney time.
- Sport category tiles launch focused searches.
- Includes app manifest, icons and a basic offline shell.

## Important limitation
This is a launchpad, not an independent live sports-data service. The live schedule and broadcast rights are researched by ChatGPT after you tap the button. It does not scrape Foxtel, Stan or other services, and it cannot guarantee every event's availability.

## Free hosting with Netlify
1. Create a free account at https://app.netlify.com/drop
2. Unzip `sports-hq.zip` on your computer.
3. Drag the `sports_hq` folder (the folder containing `index.html`) onto Netlify Drop.
4. Netlify will give you a public HTTPS website address.
5. Open that address in Safari on your iPhone.
6. Tap Share -> Add to Home Screen.

You can also deploy the folder with GitHub Pages or another static HTTPS host.

## iPhone install
The app must be served over HTTPS for its install/offline features. Open the deployed site in Safari, tap the Share icon, then Add to Home Screen.
