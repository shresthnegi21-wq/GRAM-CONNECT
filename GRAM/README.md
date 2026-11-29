# GRAM-CONNECT

A responsive marketplace demo connecting local producers with nearby buyers. Built with Vite, vanilla JavaScript, and CSS.

## Run it on Windows

1. Download and extract `GRAM-CONNECT.zip` (or open the extracted `GRAM-CONNECT` folder).
2. Install Node.js LTS from https://nodejs.org/ if it is not already installed.
3. Open Visual Studio Code, choose **File → Open Folder...**, and select the extracted `GRAM-CONNECT` folder.
4. In VS Code, choose **Terminal → New Terminal**.
5. Run these commands, one at a time:

   ```bash
   npm install
   npm run dev
   ```

6. Open the local address Vite prints (usually http://localhost:5173) in your browser.
7. To stop the website, click the terminal and press **Ctrl+C**.

## Open it on other devices

The layouts adapt to phone, tablet, and desktop screens. To let other people open the site from their own browser, publish it to a web host. This project includes `netlify.toml` for Netlify's Vite build (`npm run build`, output folder `dist`).

Quick public deploy: run `npm.CMD install` and `npm.CMD run build`, create or sign in to a Netlify account, then drag the generated `dist` folder to [Netlify Drop](https://app.netlify.com/drop). Netlify will provide a shareable `netlify.app` address. Keep in mind the demo listings and contacts remain examples; the enquiry form doesn't send to actual producers.

## What is included

- Marketplace landing page and responsive cards for 110 sample product listings across Punjab, Uttarakhand, Madhya Pradesh, and Delhi, with matching real product photos.
- Search, category, Punjab district, maximum-price, and sort filters. The district selector includes districts in Punjab, Uttarakhand, Madhya Pradesh, and Delhi.
- Full product details and a working in-browser enquiry form with sample seller contact information and listing origin.
- Producer sign-up form and dashboard with sample listings, enquiries, and order statuses.
- Add-product form. New listings and enquiry records are saved in the current browser's local storage on that device.
- Real product photos for the sample produce and goods, served by Unsplash and loaded over the internet.
- English, Hindi, and Punjabi interface language menu; a built-in buyer and producer help guide; keyboard skip link, visible focus styles, labeled controls, live result count, and reduced-motion support.

## Demo limitations

The sample seller profiles, locations, and contact details are examples, not verified producer records. New listings and enquiries are saved only in local storage on the current device; they do not sync to other visitors, and enquiries are not delivered to sellers. This site has no shared server/database, real accounts, payments, or delivery system, so a real multi-user marketplace still needs those services and verified seller information. Product photos and fonts load from the internet. Accessibility improvements are included, but no 95–98% audit score is claimed.

## Build a production bundle

Run `npm run build`. Vite writes the static site into `dist/`.





## Produce photo sources

The 21 original sample listings use their crop-matched Unsplash photos. The additional 89 fruit and vegetable varieties use distinct crop-class photographs from the [Fruit-Images-Dataset](https://github.com/Horea94/Fruit-Images-Dataset), loaded from its public image folders. The dataset is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); attribution is shown in the website footer and here. Those public sample images are small classification photos, so some may look less sharp when enlarged. Photos need an internet connection to load. If a photo server is unavailable, the listing shows a crop emoji fallback instead of an empty white card.
