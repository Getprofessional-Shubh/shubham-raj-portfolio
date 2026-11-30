# Shubham Raj portfolio: deploy guide

Files in this folder: index.html (the whole site), vercel.json, favicon.svg, apple-touch-icon.png, og-image.png (link preview card).

## Deploy on Vercel
1. Create a GitHub repo (for example shubham-raj-portfolio) and upload every file in this folder to it.
2. On vercel.com choose Add New, then Project, and import that repo.
3. Framework Preset: Other. Leave Build Command and Output Directory empty. Click Deploy.
4. Name the project exactly shubham-raj-portfolio so the link becomes https://shubham-raj-portfolio.vercel.app.
   If your link is different, open index.html and replace shubham-raj-portfolio.vercel.app with your real domain (it appears in the canonical, og:url, og:image, twitter:image and JSON-LD lines near the top).

## Make the contact form really send messages (Formspree, free)
1. Sign up at formspree.io with shubhamraj1379@gmail.com and click New Form.
2. Copy the form endpoint, which looks like https://formspree.io/f/abcdwxyz.
3. In index.html find the line const FORM_ENDPOINT='' and paste it between the quotes.
4. Push the change. Messages now arrive in your inbox. Until you do this, Send opens the visitor's email app.

## Still to add later
GitHub link: in index.html find const SOC and put your GitHub profile URL in gh:''.
