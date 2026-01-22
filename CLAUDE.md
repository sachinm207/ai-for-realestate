# AI for Real Estate - CLAUDE.md

> This site is part of the AI Tools Network. See main hub repo for overall strategy.

## Site Overview

- **Site Name**: AI for Real Estate
- **Domain**: aiforrealestate.online (TBD)
- **Target Audience**: Real estate professionals looking for AI tools
- **Primary Focus**: Agents, brokers, and investors using AI to grow their business
- **Deployment Platform**: Cloudflare Pages
- **Status**: Development
- **Repository**: https://github.com/sachinm207/ai-for-realestate

## Audience Profile

**Who they are**:
- Real estate agents (buyer's and listing agents)
- Real estate brokers and team leaders
- Property managers
- Real estate investors
- Mortgage brokers and loan officers
- Commercial real estate professionals

**Their AI pain points**:
- Lead follow-up is time-consuming, leads go cold
- Writing listing descriptions is tedious
- Property valuations take too long
- Social media marketing feels overwhelming
- Can't respond to inquiries 24/7
- Need better market analysis tools

**What they search for**:
- "best AI tools for real estate agents"
- "AI real estate lead generation"
- "AI listing description generator"
- "AI property valuation tools"
- "AI for real estate marketing"
- "real estate chatbot"
- "AI CRM for real estate"

## Site Structure

```
ai-for-realestate/
├── CLAUDE.md                    # This file
├── README.md
├── astro.config.mjs
├── package.json
├── tsconfig.json
├── public/
│   ├── favicon.svg
│   ├── robots.txt
│   └── images/
├── src/
│   ├── components/
│   │   ├── layout/
│   │   │   └── BaseLayout.astro
│   │   ├── ui/
│   │   └── tools/              # Interactive tools (React)
│   │       └── AgentToolFinder.tsx
│   ├── content/
│   │   ├── config.ts           # Content collection schemas
│   │   ├── articles/           # Blog/guide content
│   │   ├── tools/              # AI tool reviews
│   │   └── comparisons/        # Tool comparisons
│   ├── pages/
│   │   ├── index.astro
│   │   ├── about.astro
│   │   ├── contact.astro
│   │   ├── tools/
│   │   │   ├── index.astro
│   │   │   └── [slug].astro
│   │   └── guides/
│   │       ├── index.astro
│   │       └── [slug].astro
│   ├── styles/
│   │   └── global.css
│   └── utils/
│       └── affiliates.ts
└── .github/
    └── workflows/
        └── deploy.yml
```

## Interactive Tools to Build

### Primary Tool: Agent AI Tool Finder
**Purpose**: Help agents find the right AI tools for their business
**Inputs**:
- Agent type (residential, commercial, investor-focused)
- Business size (solo, team, brokerage)
- Budget range
- Primary pain point (leads, marketing, transactions, valuations)
**Output**: Personalized tool recommendations with affiliate links
**Email capture**: "Get your personalized AI toolkit" before showing results

### Secondary Tools:
1. **AI Tool Comparison Table**: Side-by-side feature comparison
2. **Commission Calculator with AI Tools**: Estimate earnings with AI efficiency
3. **Listing Description Generator**: AI-powered templates (lead magnet)

## Content Plan

### MVP Content (Launch with these)
1. Homepage - clear value prop, tool finder CTA
2. About page - trust building
3. Contact page - with form
4. 3 Tool Reviews (top affiliate potential)
5. 1 Comparison article

### Pillar Content (Post-launch)
1. "The Complete Guide to AI for Real Estate Agents"
2. "How to Build Your AI Real Estate Stack"
3. "AI Lead Generation for Real Estate: Complete Guide"

### Tool Reviews (Priority Order)
1. Roof AI Review (chatbot/lead gen)
2. Lofty (Chime) Review (CRM)
3. Epique AI Review (content writing)
4. Structurely Review (lead qualification)
5. HouseCanary Review (valuations)
6. Restb.ai Review (image analysis)

### Comparison Articles
- Best AI Chatbots for Real Estate
- Best AI CRMs for Real Estate Agents
- Best AI Listing Description Writers
- AI Property Valuation Tools Compared

## Affiliate Programs

| Tool | Program | Commission | Cookie | Status |
|------|---------|------------|--------|--------|
| Lofty (Chime) | lofty.com/partners | Varies | - | To apply |
| Roof AI | roofai.com/partners | Varies | - | To apply |
| Structurely | structurely.com/partners | Varies | - | To apply |
| Follow Up Boss | followupboss.com/affiliates | Varies | - | To apply |
| kvCORE | kvcore.com/partners | Varies | - | To apply |

## Crosslinks to Network Sites

### Outbound (this site → other sites)
- → AI for Marketers: When discussing AI marketing tools for real estate
- → AI for Sales: When discussing AI for sales/negotiation

### Inbound (other sites → this site)
- ← AI for Marketers: When discussing real estate marketing use cases
- ← AI for Sales: When discussing real estate sales

**Remember**: Maximum 2-3 network links per article, must be contextually relevant.

## SEO Targets

### Primary Keywords
| Keyword | Target Page |
|---------|-------------|
| ai tools for real estate | / |
| ai real estate tools | /tools |
| best ai for real estate agents | /tools |
| roof ai review | /tools/roof-ai |

### Long-tail Keywords
- best ai tools for real estate agents
- ai chatbot for real estate
- ai listing description generator
- free ai tools for realtors
- ai lead generation real estate
- ai property valuation

## Tech Implementation Notes

### Astro Configuration
```javascript
// astro.config.mjs
export default defineConfig({
  site: 'https://aiforrealestate.online',
  integrations: [
    tailwind(),
    react(),
    sitemap(),
  ],
  output: 'static',
});
```

### Environment Variables Needed
```
PUBLIC_SITE_URL=https://aiforrealestate.online
FORM_ENDPOINT=xxx                 # Formspree/Formspark
```

### Deployment Config
**Platform**: Cloudflare Pages
**Build command**: `npm run build`
**Output directory**: `dist`
**Node version**: 20+

## Launch Checklist

### MVP Launch (Fast)
- [ ] Homepage with value prop and CTA
- [ ] About page
- [ ] Contact page with form
- [ ] 3 tool reviews
- [ ] Basic SEO (titles, descriptions)
- [ ] Mobile responsive
- [ ] Deploy to Cloudflare Pages
- [ ] Connect custom domain

### Post-MVP
- [ ] Agent Tool Finder Quiz
- [ ] More tool reviews
- [ ] Comparison articles
- [ ] Email capture
- [ ] Analytics
- [ ] Search Console submission

## Working Conventions

### Git
- Just use `main` branch
- Commit when logical unit complete
- Push when ready to deploy

### Development
- Early monetization focus
- Ship MVP fast, iterate with revenue
- Content quality matters more than quantity

---

**Local dev**: `npm run dev`
**Build**: `npm run build`
**Preview**: `npm run preview`

---

*Last updated: January 2026*
