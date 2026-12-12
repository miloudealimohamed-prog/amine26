# Amine Digital Studio

Responsive Arabic / English / French portfolio website.

## Structure
- `index.html` — page structure
- `css/style.css` — responsive styling
- `js/main.js` — language switcher, mobile navigation, WhatsApp and Gmail contact actions

## Contact
- WhatsApp: +213 696 787 044
- Email: miloude.ali.mohamed@gmail.com

The contact buttons open prefilled WhatsApp and Gmail compose pages. They do not send automatically or store messages on a server.

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload the contents of this folder.
3. Open Settings → Pages.
4. Select Deploy from a branch, choose `main` and `/ (root)`, then Save.

## Android app launching
- In Chrome: WhatsApp and Gmail open through Android intents (WhatsApp Business also works); the web is used only if no app is installed.
- In editor previews / WebViews / in-app browsers (Telegram, Facebook...): apps cannot be launched there. The message is copied and a hint is shown instead of an error page.
- To test the buttons, publish the site (GitHub Pages) and open its link in Chrome.
