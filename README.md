# Simple Browser (PWA)

Ek halka-fulka installable browser app — address bar me link paste karein ya kuch search karein, tabs ko chaho to hide kar dein, aur site khulte hi full-display mode me chali jaati hai.

## Files
- `index.html` — poora app (React CDN se, build step nahi chahiye)
- `manifest.json` — PWA manifest (install ke liye)
- `sw.js` — service worker (offline app-shell cache)
- `icon.svg` — app icon
- `vercel.json` — sahi headers ke liye (manifest/service-worker)

## GitHub par upload karna
1. GitHub par naya repository banayein (e.g. `simple-browser`).
2. Is folder ki saari files us repo me upload/push kar dein:
   ```bash
   git init
   git add .
   git commit -m "Simple Browser PWA"
   git branch -M main
   git remote add origin https://github.com/<aapka-username>/simple-browser.git
   git push -u origin main
   ```

## Vercel par deploy karna
1. https://vercel.com par login karein (GitHub account se seedha ho jata hai).
2. "Add New Project" → apna `simple-browser` repo select karein.
3. Framework preset: **Other** (ya "Static") choose karein — koi build command nahi chahiye, root directory wahi rahega.
4. "Deploy" dabayein. Kuch second me ek link milega jaisa: `https://simple-browser-xxxx.vercel.app`

## Mobile par install karna
1. Upar wala Vercel link apne phone pe WhatsApp/message se share kar lein.
2. Us link ko phone ke **Chrome** (Android) ya **Safari** (iPhone) me kholein.
3. Browser menu me se:
   - **Android Chrome:** ⋮ menu → "Add to Home screen" / "Install app"
   - **iPhone Safari:** Share icon → "Add to Home Screen"
4. Icon home screen par aa jayega — usse khole to bilkul app jaisa (bina address bar ke) chalega.

## Desktop par install karna
Link ko Chrome/Edge me kholein → address bar ke corner me install icon (⊕) milega, usse click karein.

## Note
Kuch bade sites (jaise Google homepage, Facebook, Instagram, YouTube) apni security policy ki wajah se iframe ke andar load nahi hoti — ye un sites ka apna restriction hai, isse bypass karna theek bhi nahi hai. Wikipedia, DuckDuckGo, GitHub jaisi sites aam taur par theek chalti hain.
