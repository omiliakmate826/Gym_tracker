# Gym Log

A minimal, personal gym tracker for iPhone. Routines, sets and reps, categories, workout timer,
history by routine, and progress charts (weight, estimated max, volume).

No build step, no dependencies, no accounts. It is plain static files:

```
index.html            the whole app
manifest.webmanifest  makes it installable on the Home Screen
sw.js                 service worker (works offline)
icon-*.png            app icons
vercel.json           Vercel headers (noindex, no-cache for sw.js)
robots.txt            asks search engines not to index it
```

## Deploy

1. Create a new GitHub repository (private is fine) and push these files to it.
2. On vercel.com choose **Add New, Project**, import the repository.
3. Framework preset: **Other**. Leave the build command and output directory empty. Click **Deploy**.

## Install on your iPhone

Open your Vercel address in **Safari**, tap **Share**, then **Add to Home Screen**.
Always open the app from that Home Screen icon so your data stays in one place.

## Your data

- Everything is stored on the phone itself (browser storage). Nothing is sent anywhere.
- The Home Screen app and Safari have **separate** storage. Pick one and stick with it.
- Deleting the Home Screen icon or clearing website data **erases the log**.
  Use **History, Backup, Export** regularly and keep the file somewhere safe. **Import** restores it
  (it merges, so it never duplicates entries).

## Keeping it personal

- The site has no login. Anyone with the address could open it, but they would only see an empty app,
  because your data never leaves your phone.
- It is marked `noindex` so search engines should not list it.
- Vercel can also put a password or login in front of a deployment. The options depend on your plan, so check
  Vercel's Deployment Protection settings.

## Updating

Edit `index.html`, commit, push; Vercel redeploys. Because the app works offline, close and reopen
it twice on the phone to pick up a new version. If you change the app files, also bump `V` in `sw.js`.
