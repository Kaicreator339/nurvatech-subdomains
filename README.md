# NurvaTech Subdomain Services

## Ready for DNS Deployment

### Subdomains Prepared:
1. **clients.nurvatech.com** - Client Portal MVP
2. **services.nurvatech.com** - Service Catalog & Pricing
3. **demo.nurvatech.com** - (Coming soon) Interactive OpenClaw Demo
4. **blog.nurvatech.com** - (Coming soon) Technical Blog
5. **status.nurvatech.com** - (Coming soon) System Status

## Deployment Instructions

### When DNS is Configured:

1. **For each subdomain:**
   ```
   Type: CNAME
   Host: subdomain (e.g., clients, services, demo)
   Value: kaicreator339.github.io
   TTL: Automatic
   ```

2. **Create GitHub repositories:**
   - `nurvatech-clients`
   - `nurvatech-services` 
   - `nurvatech-demo`
   - `nurvatech-blog`
   - `nurvatech-status`

3. **Deploy each site:**
   - Push HTML files to respective repo
   - Enable GitHub Pages
   - Configure custom subdomain

## Current Status

### ✅ Ready for Immediate Deployment:
- **Client Portal:** Full-featured dashboard (clients-index.html)
- **Services Site:** Pricing & offerings (services-index.html)

### 🔄 In Development:
- Interactive OpenClaw demo
- Technical blog with AI/automation content
- System status page with monitoring

## Features Built

### Client Portal (clients.nurvatech.com):
- Project dashboard with status tracking
- File upload/sharing system
- Real-time messaging interface
- Performance metrics
- Mobile-responsive design

### Services Site (services.nurvatech.com):
- Transparent pricing tiers
- Detailed service descriptions
- Case studies & success metrics
- Consultation booking CTA
- Professional design

## Technology Stack
- **Hosting:** GitHub Pages (free)
- **SSL:** Automatic (free)
- **Email:** ImprovMX (free tier)
- **Forms:** Tally.so (free)
- **Analytics:** Plausible (free for personal)

## Next Phase (After DNS)
1. Deploy all subdomains
2. Set up monitoring & alerts
3. Implement lead capture
4. Begin marketing outreach
5. Add interactive demo

## Cost: $0
All services using free tiers of cloud platforms.