# Channel Playbooks

Read this reference when diving deep into a specific marketing channel. Each section is a tactical playbook for that channel.

## Table of Contents
1. [App Store Optimization (ASO)](#app-store-optimization)
2. [TikTok / Short-Form Video](#tiktok--short-form-video)
3. [Reddit](#reddit)
4. [Instagram](#instagram)
5. [Content Marketing / SEO](#content-marketing--seo)
6. [Paid Acquisition](#paid-acquisition)
7. [Influencer Marketing](#influencer-marketing)
8. [Email and Push](#email-and-push)
9. [Product-Led Growth](#product-led-growth)
10. [Launch Playbook](#launch-playbook)

---

## App Store Optimization

ASO is the highest-ROI activity for any app. Most of your downloads will come from app store search — optimizing for it is non-negotiable.

### Keywords
- Research keywords using available ASO tools, competitor listings, and autocomplete
- Title: include 1-2 highest-volume keywords naturally
- Subtitle (iOS) / Short description (Android): 2-3 more keywords, benefit-focused
- Keyword field (iOS): use all 100 characters, no spaces after commas, no duplicates from title
- Long description (Android): keyword-rich but readable, first 2-3 lines matter most

### Screenshots
- First 2 screenshots are the most important — they appear in search results
- Lead with the core value proposition, not the logo
- Show the app in action, not empty states
- Use captions that highlight benefits, not features ("Learn real conversation" not "Chat feature")
- Consider video preview — high impact but requires production effort

### Ratings and Reviews
- Prompt for review after a positive moment (completed a level, achieved a goal)
- Use the native review prompt (SKStoreReviewController / in-app review API)
- Never prompt on first launch or during frustration points
- Respond to negative reviews — shows you care and can flip sentiment
- Aim for 4.5+ stars; below 4.0 significantly hurts conversion

### Conversion Rate
- A/B test screenshots and descriptions if you have enough volume
- Monitor conversion rate in App Store Connect / Google Play Console
- Category benchmarks: 25-35% is average, 40%+ is strong

---

## TikTok / Short-Form Video

The highest organic reach available right now. One video can drive thousands of installs for zero cost.

### What Works for Apps
- "I built an app that..." — founder story format performs extremely well
- Screen recordings with voiceover showing the app in action
- Before/after transformations (especially for learning, fitness, productivity apps)
- Duets and stitches with relevant creators
- Trend-jacking: using trending sounds/formats with your app's twist
- "POV: you finally find an app that..." relatable hooks

### Posting Strategy
- Post 3-5 times per week minimum to find what resonates
- First 3 seconds determine everything — hook immediately
- Keep videos 15-45 seconds for best completion rate
- Use 3-5 relevant hashtags, mix popular and niche
- Post when your target audience is active (research, don't assume)
- Cross-post to Instagram Reels and YouTube Shorts — same content, triple reach

### What to Track
- Views per video (are you getting distribution?)
- Profile visits (are people curious enough to learn more?)
- Link clicks / "link in bio" mentions
- Actual installs correlated with posting days
- Save rate (high saves = algorithm boost)

### Common Mistakes
- Over-polished content that feels like an ad — raw and authentic wins
- Not including a call-to-action — tell people the app name, show how to find it
- Giving up after 10 videos — it can take 30-50 posts before one breaks through
- Ignoring comments — engagement in comments boosts distribution

---

## Reddit

Extremely powerful for niche apps but easy to get wrong. Reddit hates self-promotion but loves genuinely useful tools.

### How to Do It Right
- Find the subreddits where your target users already discuss the problem your app solves
- Participate genuinely for weeks before mentioning your app
- When you do share, lead with the value: "I built a free tool that does X" not "Check out my app"
- Share on r/sideproject, r/startups, r/indiedev, r/apple, r/androidapps for developer/early-adopter audiences
- Find niche subreddits specific to your app's domain

### Post Formats That Work
- "I spent X months building Y, here's what I learned" — journey posts with genuine insights
- Asking for feedback — people love giving opinions, and it drives curiosity
- Solving a specific problem someone posted about (then mentioning your app as one solution)
- Launch posts with context — why you built it, who it's for, what's different

### What to Avoid
- Never use multiple accounts or ask friends to upvote — Reddit detects this aggressively
- Don't spam the same post to 10 subreddits at once
- Don't be defensive about criticism — thank people and iterate
- Don't link-drop without context

---

## Instagram

Strong for visual apps, lifestyle apps, and anything where the user experience is photogenic.

### Strategy
- Reels are the growth engine — use the same short-form video strategy as TikTok
- Feed posts for social proof: user testimonials, milestone celebrations, before/after
- Stories for behind-the-scenes, polls, and engagement
- Bio link is prime real estate — use a link aggregator if needed

### Content Mix
- 60% value/educational content (tips related to your app's domain)
- 20% social proof (reviews, user stories, download milestones)
- 10% product content (feature highlights, tutorials)
- 10% personality (founder story, behind-the-scenes, failures and learnings)

---

## Content Marketing / SEO

Slow to start but compounds massively. Best for apps solving specific, searchable problems.

### Strategy
- Identify search terms your target users Google when they have the problem your app solves
- Create genuinely useful content that ranks for those terms
- Include natural mentions of your app as one solution (not the only solution — authenticity matters)
- Target long-tail keywords first — less competition, more intent

### Content Types
- "Best apps for X" — create your own listicle, include your app
- How-to guides related to your app's domain
- Comparison posts (your app vs alternatives — be honest about trade-offs)
- Problem-solution posts targeting high-intent search terms

### Distribution
- Publish on your own blog/site for SEO
- Repurpose into threads on Twitter/X and LinkedIn
- Cross-post to Medium, dev.to, or relevant community blogs
- Answer related questions on Quora with genuine, helpful responses

---

## Paid Acquisition

Only invest in paid after organic signals confirm product-market fit. Paid amplifies what already works — it doesn't fix what's broken.

### When to Start Paid
- You have a conversion rate above 25% on your app store listing
- Organic users are retaining (Day 7 retention > 15% for consumer apps)
- You know your LTV (or can estimate it from current monetization data)
- You can afford to lose the test budget entirely — that's the downside scenario

### Platform Selection
- **Apple Search Ads**: Highest intent (people are searching for apps), start here for iOS
- **Google App Campaigns**: Broad reach, Google optimizes placement across Search/YouTube/Display
- **Meta (Facebook/Instagram)**: Best targeting options, good for specific demographics
- **TikTok Ads**: Lower CPIs, good for apps with strong visual appeal
- **Reddit Ads**: Niche targeting by subreddit, lower competition

### Budget Framework
- Start with the minimum viable test: enough to get statistically significant data
- Apple Search Ads: start with £10-20/day on exact match keywords
- Meta: start with £15-25/day per ad set, test 3-4 creatives
- TikTok: start with £20-30/day, needs volume to optimize
- Run each test for 7-14 days minimum before judging

### Unit Economics
- Calculate your allowable CPI: LTV x target margin = max CPI
- Example: if average user generates £5 in revenue and you want 50% margin, max CPI is £2.50
- If CPI > LTV, you either need to improve monetization or find cheaper channels
- Track ROAS (return on ad spend) at day 7, day 30, and day 90

---

## Influencer Marketing

Can be incredibly effective for consumer apps, especially in specific niches.

### Finding Influencers
- Search TikTok and Instagram for creators in your app's domain
- Look for micro-influencers (5K-50K followers) — better engagement, affordable, more authentic
- Check their engagement rate, not just follower count (3%+ is good on Instagram, higher on TikTok)
- Look at their comments — real engagement from real people, or bot-like responses?

### Outreach
- DM is fine for micro-influencers, email for larger ones
- Lead with genuine appreciation of their content
- Offer free access to your app + payment (or revenue share)
- Let them create in their own style — scripted content from influencers always bombs
- Provide a unique promo code or link for tracking

### Pricing Benchmarks
- Micro-influencers (5-10K): often free product + £50-200
- Mid-tier (10-50K): £200-1000 per post
- Larger (50-200K): £1000-5000 per post
- These are rough — niche and engagement rate matter more than follower count

### What to Watch For
- Fake followers (check with tools like HypeAuditor or manual inspection)
- Influencers who promote a new product every day (audience is desensitized)
- Demand to see their analytics before committing to paid partnerships

---

## Email and Push

Retention marketing. Cheap, direct, and owned (no algorithm changes can take it away).

### Email
- Collect emails from your website, in-app, and any touchpoint
- Welcome sequence: 3-5 emails over 2 weeks, progressive value delivery
- Re-engagement: target users who installed but haven't opened in 7+ days
- Feature announcements: only for genuinely useful updates, not every bug fix

### Push Notifications
- Ask for permission at the right moment (after value is demonstrated, never on first launch)
- Personalize based on user behavior (what they've done in the app)
- Time-sensitive or action-oriented: "Your streak is about to expire" > "Check out our new feature"
- Limit to 2-3 per week maximum — uninstalls spike with over-notification
- A/B test everything: timing, copy, emoji vs. no emoji, deep link destination

---

## Product-Led Growth

The most powerful growth comes from the product itself. Build marketing into the experience.

### Viral Mechanics
- Make sharing frictionless and rewarding (but never required)
- Add subtle branding to shared content (watermarks, "Made with [App Name]")
- Sharing should feel like a feature, not marketing — users share because it's useful or fun
- User-generated content that naturally showcases the app

### Referral Programs
- Keep it simple: give X, get X
- Make the reward relevant (premium time, credits, unlocks — not generic discounts)
- Reduce friction: pre-written invite messages, one-tap sharing
- Track referral chains to understand your viral coefficient

### Network Effects
- Does the app get better with more users? If so, lean into this hard
- Even weak network effects (social proof, community features) create defensibility
- Consider adding lightweight multiplayer or social features if natural

---

## Launch Playbook

For apps that haven't launched yet or are doing a major relaunch.

### Pre-Launch (2-4 weeks before)
- Set up a landing page with email capture
- Create social accounts and start posting content (not about the app — about the domain)
- Reach out to beta testers in relevant communities
- Prepare press kit: screenshots, app icon, one-pager, founder story
- Draft launch posts for every platform you'll target
- Line up any influencer partnerships or cross-promotions

### Launch Day
- Submit to Product Hunt (launch at midnight PT, Tuesday-Thursday performs best)
- Post on all social channels simultaneously
- Post in relevant subreddits (have enough karma and history to not get flagged)
- Email your waitlist
- Respond to every comment and review within hours
- Monitor for technical issues — nothing kills a launch like a crash

### Post-Launch (weeks 1-4)
- Ride the momentum: share milestones, user testimonials, press coverage
- Fix the issues that early users surface — fast response builds loyalty
- Start ASO optimization based on actual search data
- Begin content marketing engine
- Evaluate what channels drove real installs and double down
