# Deploy Guide

## Vercel
1. Push to GitHub
2. vercel.com → New Project → Import repo
3. Auto-detects Astro → Deploy

## Netlify + CMS
1. Push to GitHub
2. netlify.com → New Site from Git
3. Build: `npm run build` | Dir: `dist`
4. Enable Identity + Git Gateway
5. CMS at `/admin/`

## Post-Deploy
- [ ] Update email in Contact section
- [ ] Update site name in Header/Footer
- [ ] Add real content via CMS
- [ ] Configure custom domain
