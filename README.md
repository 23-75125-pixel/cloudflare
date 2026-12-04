# Northstar site

A dependency-free static landing page that can be deployed to Cloudflare Pages or Cloudflare Workers Static Assets.

## Cloudflare Pages

1. Create a Pages project and connect this repository, or upload the folder directly.
2. Use `.` as the build output directory.
3. Leave the build command empty.

## Cloudflare Workers

Install Wrangler, then run:

```sh
npx wrangler deploy
```

The included [`wrangler.toml`](./wrangler.toml) serves the files as static assets. No server, database, or paid feature is required.

Replace `hello@example.com` in [`index.html`](./index.html) with the preferred contact address before publishing.

## Firebase Hosting

1. Install the Firebase CLI: `npm install -g firebase-tools`.
2. Sign in: `firebase login`.
3. From this folder, select or create a Firebase project:

   ```sh
   firebase use --add
   ```

4. Deploy the site:

   ```sh
   firebase deploy --only hosting
   ```

The included [`firebase.json`](./firebase.json) serves the current folder as a static site. [`script.js`](./script.js) is already compatible with Firebase Hosting; it only updates the copyright year in the footer.
