# Circle to Tenant.so Migration Guide

> A complete guide for migrating your community from Circle.so to [Tenant.so](https://tenant.so) — covering members, content, courses, payments, and everything in between.

Circle's recent price increases, media storage charges, and missing features (no built-in email, no real-time chat, no gamification) have many community builders looking for alternatives. This guide makes the switch painless.

---

## Contents

- [Why Migrate](#why-migrate)
- [What You'll Save](#what-youll-save)
- [Feature Comparison](#feature-comparison)
- [Migration Checklist](#migration-checklist)
- [Step-by-Step Guide](#step-by-step-guide)
- [Data Export from Circle](#data-export-from-circle)
- [Setting Up Tenant.so](#setting-up-tenantso)
- [Member Communication](#member-communication)
- [Post-Migration Checklist](#post-migration-checklist)
- [FAQ](#faq)
- [Support](#support)

---

## Why Migrate

### Circle's Growing Pains

- **Price increases** — Circle has raised prices multiple times, now $89/mo (Professional), $199/mo (Business), or custom (Circle Plus)
- **Transaction fees on every tier** — 2% (Professional), 1% (Business), 0.5% (Plus) — often missed when comparing "0% platform fee" competitors
- **Media storage caps** — 200GB / 500GB / 1TB by tier, with overage charges above
- **No built-in email** — Email Hub is a separate add-on starting at $99/mo, or you still need ConvertKit/Mailchimp ($79-129/mo extra)
- **Extra admin seats** — $10/mo per additional admin above your tier's cap (3 / 5 / unlimited)
- **No real-time chat** — Threaded discussions only, no live messaging
- **No gamification** — No streaks, badges, or leaderboards
- **No crypto/BNPL payments** — Limited to card payments through Stripe
- **API request overages** — Additional per-request charges above monthly quotas

### What Tenant.so Adds

- Built-in email marketing (replace ConvertKit/Mailchimp)
- Real-time chat powered by Ably
- Gamification: streaks, recognition badges, leagues
- AI-powered course assistant (Jarvis) with RAG over your course content
- Native Discord bot with milestone alerts, daily digests, and `/tenant-*` slash commands
- Free member tier (freemium signup) with paywall-aware sidebar scoping
- Crypto (including Monero/XMR), BNPL, and ACH payments at 0% platform fee
- Cascade Intelligence macro/market liveboards (for finance communities)
- Multi-tenant architecture
- Free public tools at [tools.tenant.so](https://tools.tenant.so) — Community Name Generator, Course Outline Generator, Discord Bot — every tool claimable into a Tenant.so community in one click
- 31+ built-in integrations (replace Zapier)

---

## What You'll Save

| Current Circle Stack | Monthly Cost | With Tenant.so |
|---------------------|-------------|----------------|
| Circle (Professional) | $89/mo + 2% transaction fee | Included |
| ConvertKit (1K-5K subs) | $79/mo | Included |
| Zapier (Starter) | $49/mo | Included |
| Circle Email Hub add-on (if used) | $99/mo | Included |
| Extra media storage / admin seats | $20-50/mo | Included |
| **Total** | **$237-366/mo + txn fees** | **One platform** |

**Annual savings: $2,844 - $4,392 (before Circle's 2% transaction fees)**

---

## Feature Comparison

| Feature | Circle | Tenant.so |
|---------|--------|-----------|
| Community spaces | Yes | Yes |
| Online courses | Yes | Yes |
| Events | Yes | Yes |
| Built-in email | No (Email Hub add-on $99/mo) | Yes |
| Real-time chat | No | Yes |
| Gamification | No | Yes (streaks, badges, leagues) |
| AI assistant | Circle AI Agents (Business+) | Yes (Jarvis, RAG-powered on course content) |
| Native Discord bot | No | Yes (milestone alerts, slash commands, daily digest) |
| Free member tier | Yes | Yes (with paywall-aware sidebar scoping) |
| Polls | Yes | Yes |
| DMs | Yes | Yes |
| Bookmarks | Yes | Yes |
| Media library | Yes (with storage limits) | Yes (unlimited with plan) |
| Custom domain | Yes | Yes |
| API | Yes | Yes |
| Crypto payments | No | Yes (200+ coins incl. Monero/XMR) |
| BNPL / ACH | No | Yes |
| Platform / transaction fee | 2% (Prof) / 1% (Biz) / 0.5% (Plus) | 0% (all tiers) |
| Multi-tenant | No | Yes |
| Mobile app | Yes | Beta (iOS App Store submission in progress) |
| Affiliate program | No (add-on) | Yes (built-in) |
| Cascade Intelligence (macro/market liveboards) | No | Yes (finance-community focused) |
| Free public tools funnel | No | Yes (tools.tenant.so) |

---

## Migration Checklist

### Pre-Migration

- [ ] Export all data from Circle (see [Data Export](#data-export-from-circle))
- [ ] Inventory your spaces, courses, and content
- [ ] Document your current space structure and permissions
- [ ] List all integrations you're using in Circle
- [ ] Screenshot your branding settings (colors, logo, layout)
- [ ] Note your current member count and plan
- [ ] Back up any custom CSS or code snippets

### During Migration

- [ ] Set up Tenant.so account and configure branding
- [ ] Recreate space structure
- [ ] Import/recreate courses and lessons
- [ ] Migrate key content (pinned posts, resources, FAQs)
- [ ] Set up payment plans to match current offerings
- [ ] Configure email (replaces ConvertKit/Mailchimp)
- [ ] Set up integrations
- [ ] Test the full member experience end-to-end

### Post-Migration

- [ ] Communicate migration to members (see [templates](#member-communication))
- [ ] Set up redirect from old Circle URL
- [ ] Update all external links (website, social bios, email signatures)
- [ ] Monitor member activity for first 2 weeks
- [ ] Cancel Circle subscription after transition period

---

## Step-by-Step Guide

### Step 1: Export Data from Circle

Circle allows you to export your community data:

1. Go to **Settings → General → Export Data**
2. Request a full data export
3. You'll receive a ZIP file containing:
   - Member list (CSV)
   - Posts and comments
   - Space structure
   - Course data

**Important:** Circle's export may not include:
- Uploaded media files (download these separately)
- Custom integrations/webhooks configuration
- Detailed analytics history

### Step 2: Map Your Circle Structure to Tenant.so

| Circle Concept | Tenant.so Equivalent |
|---------------|---------------------|
| Space Group | Group |
| Space (Discussion) | Space (FEED type) |
| Space (Course) | Space (COURSE type) |
| Space (Chat) | Space (CHAT type) |
| Space (Event) | Space (EVENT type) |
| Members | Members |
| Admins | Admins |
| Moderators | Moderators |
| Paywalled Spaces | Private Groups with paywall |

### Step 3: Set Up Tenant.so

1. **Create your community** at [tenant.so](https://tenant.so)
2. **Configure branding** — Upload logo, set colors, customize theme
3. **Create your Groups** — Map to your Circle Space Groups
4. **Create Spaces within Groups** — Match your Circle space structure
5. **Set up courses** — Recreate course structure (sections, lessons)
6. **Configure payments** — Connect Stripe, set up subscription plans
7. **Set up email** — Configure your sending domain (replaces ConvertKit)

### Step 4: Migrate Content

**Priority content to migrate:**
1. Course content (lessons, quizzes, resources)
2. Pinned posts and key announcements
3. Resource libraries and FAQs
4. Welcome/onboarding content
5. Community guidelines

**What to leave behind:**
- Old discussion threads (start fresh — it's healthier)
- Outdated announcements
- Low-engagement content

### Step 5: Migrate Members

Options for member migration:

**Option A: Invite Migration (Recommended)**
1. Export member email list from Circle
2. Send migration announcement email (see templates below)
3. Members sign up on Tenant.so with a special founding member link
4. Active subscriptions transfer via Stripe (same payment method)

**Option B: Gradual Migration**
1. Run both platforms simultaneously for 2-4 weeks
2. Post new content exclusively on Tenant.so
3. Post migration notices on Circle
4. Sunset Circle after transition period

### Step 6: Redirect & Sunset

1. Update your custom domain DNS to point to Tenant.so
2. Post a final announcement on Circle with new community link
3. Update all external links (website, social, email)
4. Keep Circle active (read-only) for 30 days as a grace period
5. Cancel Circle subscription

---

## Member Communication

### Announcement Email (Send 2 Weeks Before)

```
Subject: We're upgrading our community platform (here's why)

Hi [Name],

We're moving our community from Circle to Tenant.so — and it's going to be a huge upgrade for you.

Here's what's new:
- Real-time chat (no more waiting for replies)
- Built-in email (better communication from us)
- Gamification (streaks, badges, and leaderboards)
- AI assistant for courses (instant help while learning)
- Same great content and community, better experience

What you need to do:
1. Click [this link] to join the new community
2. Use the same email address you use now
3. Your subscription transfers automatically

The new community goes live on [DATE]. Circle will stay accessible (read-only) until [DATE + 30 days].

Questions? Reply to this email.

[Your name]
```

### Migration Day Post (On Circle)

```
🚀 We've moved!

Our community has a new home at [LINK].

Everything you love is still here — plus real-time chat, gamification, 
an AI course assistant, and a much better experience overall.

Join us: [LINK]

This Circle will remain read-only for 30 days, then close.
```

### Welcome Post (On Tenant.so)

```
Welcome to our new home! 🏠

If you're coming from Circle, here's what's different:
- Chat is real-time now (check out the chat spaces)
- You can earn streaks and badges for engagement
- Course assistant (Jarvis) can answer questions about lesson content
- Email updates come directly from the platform (no more ConvertKit)

Take a look around, update your profile, and say hi in the 
General Discussion space.

Glad you're here.
```

---

## Post-Migration Checklist

### Week 1
- [ ] Monitor signup rate — are members migrating?
- [ ] Send reminder email to non-migrated members
- [ ] Respond to every post and question quickly
- [ ] Fix any issues members report
- [ ] Post daily to maintain activity

### Week 2
- [ ] Second reminder to non-migrated members
- [ ] Host a live event on the new platform
- [ ] Gather feedback from migrated members
- [ ] Optimize onboarding based on feedback

### Week 3-4
- [ ] Final reminder to remaining members
- [ ] Set Circle to read-only
- [ ] Archive Circle data export for records
- [ ] Cancel Circle subscription
- [ ] Update all external links and references

---

## FAQ

### Will my members lose their subscriptions?
No. If you're using Stripe on both platforms, subscriptions can be transferred. Members keep the same payment method.

### How long does migration take?
Most communities complete the migration in 1-2 weeks. The technical setup takes a day; member migration takes 1-2 weeks.

### Can I migrate my course content?
Yes. Course structure (sections, lessons) is recreated on Tenant.so. Lesson content (text, video embeds) can be copied over. Video hosting (Vimeo, YouTube) stays the same.

### What about my custom domain?
Update your DNS records to point to Tenant.so. Your members won't notice a difference in the URL.

### Do I need to re-do my Stripe setup?
You'll connect your existing Stripe account to Tenant.so. Same account, same payment history.

### What if some members don't migrate?
This is normal. Expect 70-85% migration rate for active members. Inactive members may not migrate — that's okay. Focus on your engaged community.

---

## Support

Need help with your migration? 

- [Tenant.so Support Community](https://support.tenant.so)
- [Community Platform Comparison](https://github.com/Tenant-so/community-platform-comparison)
- [Community Builder Toolkit](https://github.com/Tenant-so/community-builder-toolkit)

---

<p align="center">
  <a href="https://tenant.so">
    <img src="https://raw.githubusercontent.com/Tenant-so/.github/main/profile/tenant-logo.png" alt="Tenant.so" width="40" />
  </a>
  <br />
  <sub>Built by <a href="https://tenant.so">Tenant.so</a> — The Community Operating System</sub>
</p>
