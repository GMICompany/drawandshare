# DrawAndShare - Constellation Creator MVP

**Simple canvas-based constellation creator that generates shareable social media images.**

## 🎯 What It Does

- Click to place stars on a beautiful dark canvas
- Stars auto-connect with glowing lines to form constellations
- Add custom text labels
- Download as PNG (1080x1080, optimized for Instagram/Twitter)
- Share directly to social media
- "Made with DrawAndShare" watermark (free tier)

## 🚀 Quick Start

### Local Testing

1. Open `index.html` in any modern browser
2. No build step, no dependencies, no backend required
3. Works completely client-side

### Deploy to GitHub Pages (Free)

1. **Create GitHub repo:**
   ```bash
   cd drawandshare
   git init
   git add .
   git commit -m "Initial commit - DrawAndShare MVP"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/drawandshare.git
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Go to repo Settings → Pages
   - Source: Deploy from branch `main` → `/root`
   - Save

3. **Done!** Your site will be live at:
   `https://YOUR_USERNAME.github.io/drawandshare/`

### Custom Domain (Optional)

1. Add `CNAME` file with your domain:
   ```
   drawandshare.com
   ```

2. Configure DNS:
   - Add CNAME record pointing to `YOUR_USERNAME.github.io`
   - Wait for propagation (5-30 mins)

## 🎨 Design Highlights

- **Warm aesthetic:** Cream (#FFF9F0) + Burnt Orange (#C85A33)
- **Classical typography:** Merriweather (serif headings) + Inter (body)
- **Asymmetric layout:** Human-designed feel, not AI-generic
- **Mobile-responsive:** Works on all devices
- **Smooth animations:** 150-400ms transitions, ease-out curves
- **Accessibility:** Semantic HTML, ARIA labels, keyboard support

## 📊 Tech Stack

- **Frontend:** Vanilla HTML + Canvas API + JavaScript
- **Styling:** Tailwind CSS (CDN)
- **Icons:** Lucide Icons (CDN)
- **Fonts:** Google Fonts (Merriweather + Inter)
- **Export:** canvas.toDataURL() for PNG generation
- **Hosting:** GitHub Pages (free, no backend needed)
- **Cost:** $0

## 🎯 MVP User Flow

1. Land on page → see example constellation
2. Click "Create Your Constellation"
3. Click canvas to place stars (10-20 stars)
4. Stars auto-connect with subtle lines
5. Add text label (optional): "My Constellation"
6. Click "Download" → PNG downloads
7. "Share to Instagram/Twitter" buttons

**Time to create:** ~60 seconds

## 🔥 Viral Mechanics

1. **Watermark on free tier:** "Made with DrawAndShare ✨" drives organic traffic
2. **Beautiful output:** People want to share visually appealing content
3. **Instant gratification:** 60 seconds from idea to shareable image
4. **Low friction:** No signup, no payment, no complexity
5. **Social proof:** Community examples showcase possibilities

## 📈 Success Metrics (Post-Launch)

- **Target:** 1K+ organic users in first month
- **Reference:** drawafish (935 HN upvotes, 20K+ users), anycrap.shop (1,184 HN upvotes)
- **Conversion funnel:** Visitors → Creators → Sharers → New Visitors

## 🛠️ Future Enhancements (Post-MVP)

- [ ] More export formats (1200x630 for Twitter cards)
- [ ] Color themes (dark mode, galaxy, nebula)
- [ ] Star size/glow controls
- [ ] Undo/redo history (currently: undo last only)
- [ ] Save/load constellations (localStorage)
- [ ] Gallery of community creations
- [ ] Premium tier: Remove watermark, HD export, custom fonts
- [ ] Analytics: Track downloads, shares, referrals

## 🎯 Why This Matters

**This is a PROOF OF CONCEPT for viral B2C tools.**

If DrawAndShare reaches 1K+ organic users, we validate:
- The marketing approach works
- People want simple, beautiful creative tools
- Viral mechanics (watermark, instant gratification) drive growth

Then we can confidently build **ClipRiff** (next project) with similar mechanics.

## 📝 Notes

- **Cost:** $0 (no backend, no hosting fees)
- **Time to build:** 2-3 hours
- **Maintenance:** None (static site)
- **Scalability:** Infinite (GitHub Pages handles traffic)

---

Built with ✨ by DrawAndShare
