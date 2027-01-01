# Civil JE 6-Month Tracker — Android PWA starter

## Is version mein kya hai
- Aapke original tracker ke sections aur records preserve kiye gaye hain.
- Data isi browser/device ke localStorage mein save hota hai.
- Service worker app shell ko cache karta hai, taaki pehli successful online visit ke baad app offline khul sake.
- Android Chrome se Home Screen par install kiya ja sakta hai, jab app HTTPS hosting par ho.

## Android par chalane ke steps (free hosting)
1. ZIP extract karein.
2. `index.html`, `manifest.webmanifest`, `sw.js`, aur `icon.svg` ko ek hi folder mein rakhein.
3. Is folder ko kisi free HTTPS static hosting par publish karein (jaise GitHub Pages).
4. Android phone mein Chrome se published URL kholein.
5. Ek baar internet ke saath app kholkar load hone dein.
6. Chrome menu → **Install app** ya **Add to Home screen** select karein.
7. App ko ek baar online kholne ke baad airplane mode mein test karein.

## Zaroori baat: online vs offline
- Offline use: supported; entries isi phone/browser mein save hoti hain.
- Online use: app internet ke saath khulta hai aur updates/cache le sakta hai.
- Is starter mein automatic cloud sync / multi-device sync abhi shamil nahi hai.
- Browser data clear karne ya phone badalne se pehle tracker ke **Export Full Backup (JSON)** ka use karein.
- Backup ko Google Drive ya kisi safe jagah par manually rakh sakte hain.

## Reminder limitation
Original tracker ke alarms browser page khula rehne par kaam karte hain. Ye native Android background alarm ka replacement nahi hai.

## Free starter scope
Is package ko host karna free tier par mumkin hai. Cloud sync, login, native APK packaging, aur reliable background notifications alag implementation steps hain.
