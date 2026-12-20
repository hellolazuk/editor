# Video Editor (editor.lazukhasan.com)

Static site — no build step. Host on GitHub Pages.

1. Upload every file in this folder to the ROOT of a GitHub repo (index.html, sw.js, manifest.webmanifest, icons, CNAME, .nojekyll).
2. Repo Settings -> Pages -> Deploy from a branch -> main / (root) -> Save.
3. Pages -> Custom domain: editor.lazukhasan.com -> Save (the CNAME file already has it).
4. Cloudflare -> lazukhasan.com -> DNS -> Add record: Type CNAME, Name `editor`, Target `<your-github-username>.github.io`, Proxy status = DNS only (grey cloud).
5. Wait until GitHub shows "DNS check successful", then tick "Enforce HTTPS".

## টিউটোরিয়াল পেজ
`tutorial.html` খুলে ফাইলের ভেতরের `LESSONS` তালিকায় প্রতিটা পাঠের `yt` ঘরে YouTube লিংক বা ID বসান। খালি থাকলে "শীঘ্রই আসছে" দেখাবে।
