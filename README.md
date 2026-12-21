# Video Editor (editor.lazukhasan.com)

Static site — no build step. Host on GitHub Pages.

1. Upload every file in this folder to the ROOT of a GitHub repo (index.html, sw.js, manifest.webmanifest, icons, CNAME, .nojekyll).
2. Repo Settings -> Pages -> Deploy from a branch -> main / (root) -> Save.
3. Pages -> Custom domain: editor.lazukhasan.com -> Save (the CNAME file already has it).
4. Cloudflare -> lazukhasan.com -> DNS -> Add record: Type CNAME, Name `editor`, Target `<your-github-username>.github.io`, Proxy status = DNS only (grey cloud).
5. Wait until GitHub shows "DNS check successful", then tick "Enforce HTTPS".

## টিউটোরিয়াল পেজ
`tutorial.html` খুলে ফাইলের ভেতরের `LESSONS` তালিকায় প্রতিটা পাঠের `yt` ঘরে YouTube লিংক বা ID বসান। খালি থাকলে "শীঘ্রই আসছে" দেখাবে।

## স্টক ফুটেজ (Pixabay)
বাম মেনুর "স্টক ফুটেজ" ট্যাবে প্রতিটা ব্যবহারকারী নিজের ফ্রি Pixabay API key দেয় (browser-এ সেভ থাকে)।
সবার জন্য একটা key দিতে চাইলে index.html-এ `PX_DEFAULT_KEY` ফাঁকা স্ট্রিংয়ের জায়গায় বসান (প্রতি মিনিটে ১০০ রিকোয়েস্টের লিমিট সবাই ভাগ করবে)।

## শুরুর স্ক্রিন ও ধাপে ধাপে workflow
খুললে তিনটা কার্ড: নতুন তৈরি, AI দিয়ে তৈরি, বাল্ক। প্রতিটার পর ফুটেজ আপলোড, তারপর full-width এডিটর।
AI ফ্লোতে টপিক, ভাষা, সাইজ ও কার্ডের সংখ্যা (১–১০) দিলে হুক-কার্ড আসে, বেছে নিয়ে এডিটরে যাওয়া যায়।

## সেটিংস ও AI আইকন
হোম বা হেডারের ⚙ থেকে সেটিংস পেজ: Gemini ও Pixabay key সেভ/যাচাই/মোছা, ব্যাকআপ নামানো ও ফেরানো।
ডানে ভাসমান AI আইকন দিয়ে রেজাল্ট sidebar খোলা-বন্ধ হয় (Esc-ও চলে)। হুকের কার্ড থেকে পোস্ট/থ্রেড বানালে সেটা ওই হুকের সাথে ট্যাব হয়ে জোড়া থাকে।
