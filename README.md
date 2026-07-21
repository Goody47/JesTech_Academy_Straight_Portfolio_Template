# 🌟 JesTech Academy Portfolio Template

Your launch pad for a professional, employer-ready portfolio.

## 🚀 Quick Start (2 minutes)

### **Option A: One-Click Deploy (Easiest)**
1. Click the button below:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/jestechsolutions-portfolio-template&project-name=my-portfolio&repository-name=my-portfolio)

2. When Vercel asks, **sign in with GitHub** (or create a free account)
3. Click **Create** — your site deploys automatically
4. Your live URL appears at the top (e.g., `my-portfolio.vercel.app`)

### **Option B: Manual Fork**
1. Click **Fork** (top right) to create your own copy
2. Go to your fork's settings → **Vercel** → connect
3. Deploy button appears — click it
4. Live!

---

## ✏️ Customizing Your Portfolio

All edit zones are **clearly marked** in `index.html`:

### **Zone 1: Page Title** (line 12)
```html
<title>Your Name — AI Business Operations Specialist</title>
```
→ Change to your real name

### **Zone 2: Sidebar** (name, title, contact)
- Your name & tagline
- Email link
- LinkedIn URL
- CV link

### **Zone 3: About Section** (your background)
- 150-word bio
- Target roles (edit the tags)
- Stats (interviews, applications, etc.)

### **Zone 4: Projects** (portfolio pieces)
Replace `🔒 Coming soon` with:
```html
<a class="view" href="brightpath-audit.pdf" target="_blank" rel="noopener">View report →</a>
```
Then upload your PDF to the repo.

### **Zone 5: Skills** (your expertise)
Keep what's relevant; add your own.

### **Zone 6: Contact** (email + footer)
Update your email and LinkedIn handle.

---

## 📁 Uploading Your Projects

Each time you complete a project:

1. **In your GitHub repo**, click **Add file** → **Upload files**
2. Select your PDF (e.g., `brightpath-audit.pdf`)
3. Commit the change
4. **Vercel auto-deploys** (your site updates in ~1 min)
5. The project link now works live on your site

---

## 🎨 Customizing Colors

The palette is at the top of `index.html`:

```css
:root {
  --accent:  #5eead4;   /* Change this to your favourite colour */
  --bg:      #0f172a;
  --bright:  #e2e8f0;
  /* ... */
}
```

Try [colourhexa.com](https://www.colorhexa.com/) to find hex codes.

---

## 🆘 Troubleshooting

**"My site won't deploy"** → Check Vercel dashboard; usually a GitHub auth issue. Reconnect your repo.

**"My changes aren't showing"** → Give Vercel ~2 mins to rebuild. Hard refresh your browser (Cmd+Shift+R).

**"PDF links are broken"** → Make sure the filename in `href="..."` exactly matches the uploaded file name (including capitals).

---

## 📚 Week-by-Week Portfolio Checklist

As you progress through the Academy, unlock your portfolio:

- **Week 2** → Brightpath Audit ✅ (already unlocked)
- **Week 3** → CV + LinkedIn profile
- **Week 5** → Project Charter
- **Week 6** → Business Analysis Report
- **Week 7** → Process Map + Automation Proposal
- **Week 9** → KPI Dashboard
- **Week 10** → Executive Presentation
- **Week 12** → Capstone

---

## 💡 Pro Tips

- **Custom Domain:** Once your portfolio is live, you can buy a domain (£10/year) and point it to Vercel for `yourname.com`
- **LinkedIn Featured Section:** Add your portfolio URL to your LinkedIn Featured section to showcase it
- **Share the URL:** Start sharing your portfolio link in job applications and networking messages from Week 3 onwards

---

Built with ❤️ at [JesTech Academy](https://jestechsolutions.co.uk/academy)
