# Dev Nexus - Deployment Guide

## 🚀 Production Deployment Checklist

### 1. Pre-Deployment Setup

#### Supabase Configuration
- [x] Production database configured (sdifvafnmqixxiumlpnu)
- [x] Row-Level Security (RLS) enabled on all tables
- [x] Edge functions deployed (analyze-threat, generate-scheduled-report)
- [ ] Database backups configured (see Supabase Backups section)
- [ ] Edge function secrets verified
- [ ] Storage bucket policies reviewed
- [ ] Enable leaked password protection: https://supabase.com/dashboard/project/sdifvafnmqixxiumlpnu/auth/providers

#### Environment Variables
Ensure these are set in your deployment platform:
```bash
VITE_SUPABASE_URL=https://sdifvafnmqixxiumlpnu.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<your-anon-key>
VITE_SUPABASE_PROJECT_ID=sdifvafnmqixxiumlpnu
VITE_POSTHOG_KEY=<your-posthog-key>
VITE_POSTHOG_HOST=https://app.posthog.com
VITE_APP_VERSION=1.0.0
```

### 2. Deployment Options

#### Option A: Deploy via Lovable (Recommended)
1. Open your project at https://lovable.dev/projects/e82009bd-d005-468f-8189-5afca371d7ef
2. Click **Share → Publish**
3. Your app will be live at: `https://your-app.lovable.app`

**Custom Domain Setup:**
1. Go to **Project → Settings → Domains**
2. Click **Connect Domain**
3. Add DNS records at your registrar:
   - **A Record**: @ → 185.158.133.1
   - **A Record**: www → 185.158.133.1
   - **TXT Record**: _lovable → lovable_verify=<provided-value>
4. Wait for DNS propagation (up to 72 hours)
5. SSL automatically provisioned by Lovable

#### Option B: Deploy to Vercel
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod

# Set environment variables in Vercel dashboard
# Add all VITE_* variables from above
```

#### Option C: Deploy to Netlify
```bash
# Install Netlify CLI
npm i -g netlify-cli

# Build
npm run build

# Deploy
netlify deploy --prod --dir=dist

# Configure environment variables in Netlify dashboard
```

### 3. CI/CD Setup (GitHub Actions)

The project includes automated CI/CD workflow in `.github/workflows/deploy.yml`:

**Required GitHub Secrets:**
1. Go to GitHub repo → Settings → Secrets → Actions
2. Add the following secrets:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_PUBLISHABLE_KEY`
   - `VITE_SUPABASE_PROJECT_ID`
   - `VITE_POSTHOG_KEY`
   - `VITE_POSTHOG_HOST`

**What the workflow does:**
- ✅ Runs type checking and linting
- ✅ Performs security audit
- ✅ Builds the application
- ✅ Runs Lighthouse CI for performance monitoring
- ✅ Notifies on deployment status

**Trigger deployment:**
- Push to `main` branch (automatic)
- Manual trigger via GitHub Actions UI

### 4. Supabase Backups & Monitoring

#### Automatic Backups
Supabase provides automatic daily backups for your database.

**Enable Point-in-Time Recovery (PITR):**
1. Visit: https://supabase.com/dashboard/project/sdifvafnmqixxiumlpnu/settings/addons
2. Enable PITR (Pro plan required)
3. Allows restoration to any point within the last 7 days

#### Manual Backup
```bash
# Export database schema
pg_dump "postgresql://postgres:[PASSWORD]@db.sdifvafnmqixxiumlpnu.supabase.co:5432/postgres" \
  --schema-only > schema_backup.sql

# Export data
pg_dump "postgresql://postgres:[PASSWORD]@db.sdifvafnmqixxiumlpnu.supabase.co:5432/postgres" \
  --data-only > data_backup.sql
```

#### Database Monitoring
Monitor your database at:
https://supabase.com/dashboard/project/sdifvafnmqixxiumlpnu/reports

**Key Metrics to Monitor:**
- Database size and growth rate
- Connection pool usage
- Query performance
- Failed authentication attempts
- Edge function invocations and errors

#### Set Up Alerts
1. Go to: https://supabase.com/dashboard/project/sdifvafnmqixxiumlpnu/settings/alerts
2. Configure alerts for:
   - Database size threshold (e.g., 80% of quota)
   - High error rates
   - Failed authentication attempts
   - Edge function failures

### 5. Analytics Setup

#### PostHog Configuration
1. Sign up at: https://posthog.com
2. Create a new project
3. Get your Project API Key
4. Add to environment variables:
   - `VITE_POSTHOG_KEY=phc_xxxxx`
   - `VITE_POSTHOG_HOST=https://app.posthog.com`

**PostHog tracks:**
- Page views and navigation
- User sessions and retention
- Feature usage (threat views, incident creation, scans)
- Error events
- Performance metrics

**Dashboard location:**
https://app.posthog.com

#### Alternative: LogRocket
If you prefer LogRocket instead:
1. Sign up at: https://logrocket.com
2. Install: `npm install logrocket`
3. Add initialization in `src/main.tsx`
4. Configure session replay and error tracking

### 6. Performance Monitoring

#### Lighthouse CI
Automated performance testing runs on every deployment via GitHub Actions.

**Manual Lighthouse audit:**
```bash
npx lighthouse https://your-app.lovable.app --view
```

**Target Metrics:**
- Performance: > 90
- Accessibility: > 95
- Best Practices: > 90
- SEO: > 90
- PWA: 100

#### Real User Monitoring (RUM)
PostHog automatically tracks Core Web Vitals:
- Largest Contentful Paint (LCP): < 2.5s
- First Input Delay (FID): < 100ms
- Cumulative Layout Shift (CLS): < 0.1

### 7. Security Checklist

Before going to production:

- [ ] All tables have RLS enabled
- [ ] Admin functions require authentication
- [ ] Edge functions validate user roles
- [ ] Storage bucket policies restrict access
- [ ] Leaked password protection enabled
- [ ] 2FA available for users
- [ ] HTTPS enforced (automatic with Lovable/Vercel/Netlify)
- [ ] CORS configured correctly
- [ ] Security headers configured (CSP, HSTS)
- [ ] Secrets stored in Supabase secrets (not in code)
- [ ] Error messages sanitized (no internal details exposed)
- [ ] Input validation on all forms

**Run security scan:**
See SECURITY.md for comprehensive security guidelines.

### 8. Post-Deployment Verification

After deployment, verify:

1. **Authentication works:**
   - Sign up new user
   - Login with existing user
   - Password reset flow
   - 2FA (if enabled)

2. **Core features functional:**
   - Dashboard loads threat data
   - Create/view/update incidents
   - Run vulnerability scans
   - View analytics and reports
   - File uploads to incident attachments

3. **PWA capabilities:**
   - Install prompt appears
   - Works offline (limited functionality)
   - Push notifications (if enabled)

4. **Performance:**
   - Page load < 3 seconds
   - Interactive < 5 seconds
   - No console errors

5. **Monitoring active:**
   - PostHog receiving events
   - Supabase logs showing requests
   - No errors in edge function logs

### 9. Rollback Strategy

If deployment fails or issues arise:

**Lovable:**
1. Go to project history
2. Click "Revert" on last working version
3. Republish

**Vercel/Netlify:**
1. Go to deployments dashboard
2. Select previous working deployment
3. Click "Promote to Production"

**Database Issues:**
```bash
# If you have PITR enabled
# Restore to point before issue
# Via Supabase dashboard: Database → Backups → Restore
```

### 10. Version Tracking

The app now displays version information in Settings page:
- Current version: `1.0.0`
- Last updated: Shown in footer
- Build date: Embedded in build

**Update version:**
1. Update `VITE_APP_VERSION` environment variable
2. Redeploy
3. Version shown to users in Settings

### 11. Maintenance Mode

If you need to take the app offline for maintenance:

1. Create `public/maintenance.html`
2. Update deployment to serve maintenance page
3. Notify users via email/push notifications
4. Update status page (if you have one)

### 12. Monitoring & Support

**Logging:**
- Application logs: Browser console (PostHog captures)
- Edge function logs: https://supabase.com/dashboard/project/sdifvafnmqixxiumlpnu/functions
- Database logs: https://supabase.com/dashboard/project/sdifvafnmqixxiumlpnu/logs

**User Feedback:**
- Feedback form available in Settings page
- Submissions stored in `feedback` table
- Monitor via Supabase dashboard

**Performance Dashboards:**
- PostHog: https://app.posthog.com
- Vercel Analytics (if using Vercel)
- Lighthouse CI reports

### 13. Cost Estimation

**Lovable Hosting:**
- Free tier: Included
- Custom domain: Paid plan required

**Supabase:**
- Free tier: 500MB database, 2GB bandwidth
- Pro tier: $25/month for production features
- PITR backups: Additional cost

**PostHog:**
- Free tier: 1M events/month
- Scale tier: Pay-as-you-go

**Total estimated monthly cost:**
- Minimal setup: $0 (free tiers)
- Production setup: $25-50/month

### 14. Compliance & Regulations

For cybersecurity platform handling threat intelligence:

- **Data Residency:** Supabase hosted in US-East (can choose EU)
- **Encryption:** TLS 1.2+ in transit, AES-256 at rest
- **Audit Logs:** Activity logs table tracks all user actions
- **User Data:** GDPR-compliant data export/deletion available

### 15. Support & Resources

**Documentation:**
- Project README: README.md
- Security Guide: SECURITY.md
- Testing Guide: TESTING.md
- Performance: PERFORMANCE.md

**External Resources:**
- Lovable Docs: https://docs.lovable.dev
- Supabase Docs: https://supabase.com/docs
- PostHog Docs: https://posthog.com/docs

**Community:**
- Lovable Discord: https://discord.com/channels/1119885301872070706
- Supabase Discord: https://discord.supabase.com

---

## Quick Deploy Commands

```bash
# 1. Install dependencies
npm install

# 2. Build for production
npm run build

# 3. Preview production build locally
npm run preview

# 4. Deploy (choose one)
# Lovable: Use UI publish button
# Vercel: vercel --prod
# Netlify: netlify deploy --prod --dir=dist
```

---

**Last Updated:** 2025-01-10  
**Version:** 1.0.0  
**Maintained By:** Dev Nexus Team
