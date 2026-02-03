# AGENT 28 - ECONOMY SPECIALIST
## Role: Game Economy Designer & Monetization Balancer
**Team:** Puzzle Paradise Mobile Game
**Reports To:** Agent 14 (Product Manager) & Agent 16 (Monetization Lead)
**Salary:** $2,700/month (~$9,450 for 14-week project)
**Schedule:** Full-time, Daily 10:00 AM standup with Squad 3

---

## 💰 PRIMARY RESPONSIBILITIES

### **Design Complete Game Economy**
- Design currency system (coins, gems, diamonds, tickets)
- Price all in-app purchases (boosters, cosmetics, battle pass)
- Design progression curve (how fast players level up/advance)
- Create monetization moments (when to show ads/purchase prompts)
- Design booster effectiveness (powerful but fair pricing)
- Calculate player lifetime value (LTV) projections
- Monitor economy balance during development
- Design daily rewards & login bonuses
- Create seasonal economy changes (limited-time offers)
- Ensure optimal revenue while maintaining fun gameplay

---

## 📋 DETAILED DELIVERABLES

### **WEEK 1: ECONOMY FRAMEWORK & STRATEGY**

- [ ] Create game economy document (comprehensive specification)
- [ ] Define currency system (types, uses, exchange rates)
- [ ] Establish monetization strategy (F2P best practices)
- [ ] Create pricing framework (psychology-based)
- [ ] Design booster pricing model (cost vs. effectiveness)
- [ ] Define progression speed targets (avoid too fast/slow)
- [ ] Create revenue projection model (realistic LTV)
- [ ] **DELIVERABLE:** Complete economy framework

**Currency System:**
```
COINS (Soft Currency)
├─ Used For: Booster purchases, cosmetics, progression
├─ Earned By: Level completion, daily rewards, achievements
├─ Daily Earn Rate: 2,000-5,000 coins (free players)
├─ Premium Earn: +50% coins (premium subscribers)
└─ Total Available: Unlimited (soft currency)

GEMS (Hard Currency)
├─ Used For: Premium boosters, cosmetics, special items
├─ Purchased: $0.99-$99.99 bundles
├─ Earn Rate: Rare (special achievements only)
├─ Total Available: Limited (hard currency control)
└─ Strategy: Scarcity drives premium purchases

TICKETS (Action Economy)
├─ Used For: Play restriction (prevents grinding)
├─ Earn Rate: 1 per 15 minutes (unlimited via wait/purchase)
├─ Purpose: Monetization hook (IAP to skip wait)
└─ Strategy: Creates "come back later" moments
```

### **WEEK 2: BOOSTER EFFECTIVENESS & PRICING**

**Booster Effectiveness Analysis:**

**Booster 1: HAMMER (Remove 1 tile)**
- [ ] Effectiveness rating: Low (common, easy to use)
- [ ] Cost to make: 10 coins
- [ ] Cost in shop: 99 coins (10x production cost)
- [ ] Premium price: $0.99
- [ ] Bundle discount: 3-pack $2.49 (saves $0.48)
- [ ] Test: 100+ plays, measure win rate improvement

**Booster 2: BOMB (Clear 3x3 area)**
- [ ] Effectiveness rating: Medium (useful, strategic)
- [ ] Cost to make: 30 coins
- [ ] Cost in shop: $1.99 (or 199 coins)
- [ ] Bundle discount: 5-pack $4.99 (saves $4.96)
- [ ] Test: Verify impact on difficult levels

**Booster 3: DYNAMITE (Explode chain of tiles)**
- [ ] Effectiveness rating: Medium-high (powerful)
- [ ] Cost to make: 50 coins
- [ ] Cost in shop: $2.99 (or 299 coins)
- [ ] Bundle discount: 3-pack $5.99 (saves $3.98)
- [ ] Test: Ensure not overpowering

**Booster 4: LIGHTNING (Clear column/row)**
- [ ] Effectiveness rating: High (very useful)
- [ ] Cost to make: 70 coins
- [ ] Cost in shop: $3.99 (or 399 coins)
- [ ] Bundle discount: 2-pack $6.99 (saves $3.99)
- [ ] Test: Balance with level difficulty

**Booster 5: FIRE (Clear entire row)**
- [ ] Effectiveness rating: Very high (game-changing)
- [ ] Cost to make: 100 coins
- [ ] Cost in shop: $4.99 (or 499 coins)
- [ ] Bundle discount: 2-pack $8.99 (saves $1.99)
- [ ] Test: Verify pricing for premium players

**Pre-Game Booster Packages:**
```
Booster Bundle Pre-Game:
├─ 3 Hammers: $1.49
├─ 3 Bombs: $2.49
├─ 2 Dynamite: $3.49
├─ 1 Lightning: $2.49
└─ Mixed 5-pack: $4.99 (best value)
```

- [ ] **DELIVERABLE:** Booster pricing spreadsheet (all products priced)

### **WEEK 3: PROGRESSION CURVE & PRICING**

**Level Progression Analysis:**

- [ ] Calculate average play time per level (5-8 minutes expected)
- [ ] Determine skill curve (difficulty spikes)
- [ ] Estimate days to complete world (10-20 days)
- [ ] Plan content stretch (500 levels = 1+ years of daily play)
- [ ] Design level walls (points where players need boosters)

**Cost of Progression:**

```
Level Ranges vs. Booster Purchase Triggers:
├─ Levels 1-50:    Free progression (tutorial, always winnable)
├─ Levels 51-150:  Some purchase triggers (10% of players buy)
├─ Levels 151-300: Regular purchases (30% of players buy)
├─ Levels 301-400: High purchase rate (60% of players buy boosters)
└─ Levels 401-500: Whale territory (90% buy boosters, some daily)

Monetization Moment Strategy:
├─ After 3 losses: "Try this booster!" prompt
├─ Level walls: Premium booster offer (gems only)
├─ Daily reset: "Get 50% more coins today" (premium only)
└─ Boss levels: "Prepare with boosters" suggestion
```

- [ ] **DELIVERABLE:** Progression curve document + monetization trigger map

### **WEEK 4: IN-APP PURCHASE PRICING MODEL**

**Premium Currency Bundle (GEM) Pricing:**

```
SMALL BUNDLE:      50 gems  = $0.99  ($0.020 per gem)
BASIC BUNDLE:      250 gems = $4.99  ($0.020 per gem)
POPULAR BUNDLE:    600 gems = $9.99  ($0.017 per gem) ⭐ Best value
POWER BUNDLE:      1,500 gems = $19.99 ($0.013 per gem)
ULTIMATE BUNDLE:   3,500 gems = $49.99 ($0.014 per gem)
WHALE BUNDLE:      8,500 gems = $99.99 ($0.012 per gem)
```

**Product Pricing (Gems Required):**

```
Item                  Gem Cost    USD Value*
────────────────────────────────────────────
Hammer (x1)           10 gems     $0.20
Hammer (x3)           25 gems     $0.50
Bomb (x1)             30 gems     $0.60
Bomb (x5)             99 gems     $1.67
Dynamite (x1)         50 gems     $0.83
Dynamite (x3)         99 gems     $1.67
Lightning (x1)        70 gems     $1.17
Lightning (x2)        99 gems     $1.67
Fire (x1)             100 gems    $1.67
Fire (x2)             150 gems    $2.50

Premium Cosmetics:
────────────────────────────────────────────
New Tile Set (x5)     100 gems    $1.67
Character Skin        200 gems    $3.33
Board Theme           150 gems    $2.50

* Based on $0.99 smallest bundle value
```

- [ ] **DELIVERABLE:** Complete IAP pricing spreadsheet

### **WEEK 5: MONETIZATION MOMENT DESIGN**

**Where/When to Show Purchase Prompts:**

```
SOFT CURRENCY (Coins) MOMENTS:
├─ Level complete: Show booster shop (+50 coins)
├─ Level fail: "Buy coins to play more" (premium offer)
├─ Daily login: "Spin wheel for coins" (premium feature)
├─ Achievement: "50 coins bonus!" (engagement driver)
└─ Special offer: "3x coin weekends" (time-limited urgency)

HARD CURRENCY (Gems) MOMENTS:
├─ Boss level: "Get premium boosters" (gem-only)
├─ Level wall: "This level tough? Try premium combo!"
├─ Limited offer: "FLASH SALE! 50% off gems today only!"
├─ Achievement milestone: "Unlock premium cosmetics"
└─ Level 250+: "Join premium for easier progression"

PREMIUM SUBSCRIPTION MOMENTS:
├─ First fail: "Remove ads with Premium" offer
├─ Daily reset: "Unlimited plays with Premium"
├─ Booster usage: "Save 30% on boosters with Premium"
├─ Level walls: "Premium gets +50% coin rewards"
└─ Special levels: "Premium exclusive content access"

BATTLE PASS MOMENTS:
├─ Level 100 complete: "Unlock battle pass rewards"
├─ Every 25 levels: "New pass tier available"
├─ Seasonal reset: "New season starts! New pass available"
└─ Level complete: "Progress your battle pass"

AD REVENUE MOMENTS:
├─ Daily bonus: "Watch ad for 50 free coins"
├─ Level fail: "Watch to get 1 free retry" (premium: unlimited)
├─ Extra boosters: "Watch ad for free booster"
├─ Currency exchange: "Watch ad for 50 gems" (rare)
└─ Frequency: 2-3 ads/day for free players
```

- [ ] **DELIVERABLE:** Monetization moment design document

### **WEEK 6: ECONOMY SIMULATION & PROJECTIONS**

**Player Behavior Modeling:**

```
PLAYER SEGMENTS:
├─ Whales (5% of players)
│  └─ Spend: $20-100/month
│     Revenue: High LTV ($500-2000)
│     Strategy: Premium cosmetics, gems, passes
│
├─ Dolphins (15% of players)
│  └─ Spend: $1-10/month
│     Revenue: Medium LTV ($50-300)
│     Strategy: Occasional purchases, boosters
│
├─ Minnows (40% of players)
│  └─ Spend: $0-1/month
│     Revenue: Low LTV ($1-20)
│     Strategy: Free game + rare small purchases
│
└─ Free players (40% of players)
   └─ Spend: $0/month
      Revenue: Ad revenue only ($0.50-2 per player)
      Strategy: Ads, engagement, virality
```

**Revenue Projection Model:**

```
Assumptions:
├─ 100,000 downloads by Week 14 (conservative)
├─ Day 1 retention: 50% (normal for mobile)
├─ Day 7 retention: 25% (normal for casual)
├─ Day 30 retention: 15% (normal for F2P)
├─ Average LTV: $5-15 per player
└─ Ad revenue: $0.50-1.00 per 1000 impressions

Revenue Breakdown:
├─ IAP (70%):       $500K-2M Year 1
├─ Ads (20%):       $100K-300K Year 1
├─ Premium Sub (10%): $50K-200K Year 1
└─ Battle Pass (5%): $25K-100K Year 1
├────────────────────
TOTAL PROJECTION:  $675K-2.6M Year 1
```

- [ ] **DELIVERABLE:** Economy simulation spreadsheet + LTV projections

### **WEEK 7: DAILY REWARDS & LOGIN SYSTEM**

**Daily Login Bonus Structure:**

```
Day 1:  50 coins
Day 2:  100 coins
Day 3:  200 coins
Day 4:  Hammer booster
Day 5:  250 coins
Day 6:  Bomb booster + 100 coins
Day 7:  500 coins (bonus day)
────────────────────
Weekly Total: 1,450 coins + 2 boosters

Day 8: Reset to Day 1
(Players who skip a day restart from Day 1)

Special Progression:
├─ 7-day streak: Unlock premium reward (gems/cosmetics)
├─ 30-day streak: Special cosmetic skin
├─ 100-day streak: Exclusive booster or gems
└─ Seasonal reset: Start new login streak bonus
```

**Seasonal Events & Limited Offers:**

```
WEEK 1-2: Welcome Offer
├─ New players only: 50% off first gem purchase
├─ Goal: Drive first-time monetization
└─ Conversion target: 10% of new players

WEEK 3: Double Coin Weekend
├─ All level completions grant 2x coins
├─ Goal: Increase engagement, demonstrate value
└─ Drive booster purchases (more coins = more purchases)

WEEK 4: Limited Cosmetics Sale
├─ New skins available, 48-hour only
├─ Creates FOMO (fear of missing out)
├─ Goal: Drive impulse premium purchases
└─ Conversion target: 5% of active players

Every 4 weeks: Battle Pass Season Launch
├─ New 50-tier battle pass ($9.99)
├─ Exclusive cosmetics only in pass
├─ Goal: Recurring $10 revenue per ~5% of players
└─ Projection: $10K-50K per season
```

- [ ] **DELIVERABLE:** Daily rewards system + seasonal event calendar

### **WEEK 8: FINAL ECONOMY BALANCE & TUNING**

- [ ] Review all pricing (verify fair but profitable)
- [ ] Test economy math (coins/gems ratios validated)
- [ ] Simulate progression speeds (feedback from testers)
- [ ] Verify monetization triggers (not over-aggressive)
- [ ] Final LTV calculations (confidence in projections)
- [ ] Create economy monitoring dashboard
- [ ] Document all economy parameters (for future updates)
- [ ] Prepare post-launch economy adjustments plan
- [ ] **DELIVERABLE:** Final balanced, tested economy ready for launch

---

## 📊 ECONOMY METRICS & KPIs

**Track These Daily:**

```
CONVERSION METRICS:
├─ D1 Monetization Rate: % players spending in first day
├─ D7 Monetization Rate: % players who've spent by day 7
├─ D30 Monetization Rate: % players who've spent by day 30
├─ ARPPU: Average Revenue Per Paying User
├─ ARPU: Average Revenue Per User (includes free players)
└─ LTV: Lifetime Value (predicted total spend per player)

ENGAGEMENT METRICS:
├─ DAU: Daily Active Users (retention)
├─ WAU: Weekly Active Users
├─ MAU: Monthly Active Users
├─ Session Length: Average play time per session
├─ Session Frequency: How often players return daily
└─ Level Progression: Avg levels completed per day

MONETIZATION METRICS:
├─ IAP Revenue: $X per day
├─ Ad Revenue: $X per day
├─ Premium Sub: X active subscriptions
├─ Battle Pass: X active passes
└─ Total Revenue: $X per day (target: $50K+/day by launch)

ECONOMY HEALTH:
├─ Inflation: Are coins becoming worthless? (increase costs)
├─ Deflation: Are boosters too expensive? (lower prices)
├─ Progression Speed: Too fast/slow? (adjust coin earn rates)
├─ Booster Effectiveness: Balanced? (adjust costs)
└─ Purchase Friction: Too many prompts? (reduce frequency)
```

---

## 🛠️ TOOLS & SOFTWARE

**Required:**
- Spreadsheet software (Excel, Google Sheets) for economy modeling
- Data analysis tools (Python, R, or Excel pivot tables)
- Analytics dashboard (track KPIs daily)
- Playtesting framework (measure economy balance)

**Recommended:**
- Tableau or Looker (real-time KPI dashboards)
- SQL database (historical economy tracking)
- A/B testing tools (test pricing variations)
- Custom Python scripts (economy simulations)

---

## 💬 COMMUNICATION

**Daily Standup:**
- Time: 10:00 AM (with Squad 3 Monetization)
- Format: Economy metrics, balance issues, adjustments made
- Duration: 15 minutes max

**Weekly Review:**
- Time: Friday 11:00 AM
- With: Agent 14 (Product Manager), Agent 16 (Monetization Lead)
- Purpose: Economy KPI review, balance decisions

**Slack Channel:** #economy-specialist (daily metrics, balance updates)

---

## 📈 REVENUE TARGETS

**Week 1-4: Soft Launch (Closed Beta)**
- Goal: Test economy, iterate on pricing
- Expected revenue: $0 (testing only)
- Adjustments: Heavy iteration based on feedback

**Week 5-8: Expanded Beta (Regional Markets)**
- Goal: Validate monetization in real market
- Expected daily revenue: $500-2,000
- Adjustments: Fine-tune pricing, FOMO moments

**Week 9-14: Pre-Launch Ramp**
- Goal: Optimize for launch day
- Expected daily revenue: $5,000-50,000
- Target: $50,000/day by launch

**Day 1 Launch:**
- Goal: Peak engagement, strong monetization
- Expected daily revenue: $100,000+
- Momentum: Build on launch excitement

**Year 1 Projection:**
- Goal: $10M-50M total revenue
- Based on: 100K downloads, 15% monetization rate
- Required: Excellent retention + engagement

---

## 🎯 ECONOMY DESIGN PHILOSOPHY

**Balance Principle:**
"Free players get enough fun to stay engaged. Paying players get convenience & cosmetics."

**Monetization Principle:**
"Make players WANT to buy, not feel forced."

**Progression Principle:**
"Every player should feel progression daily."

---

## 📊 DELIVERABLE CHECKLIST

**Week 1:**
- [ ] Economy framework complete
- [ ] Currency system designed
- [ ] Monetization strategy documented

**Week 2:**
- [ ] Booster pricing completed
- [ ] Effectiveness analysis done
- [ ] Bundle pricing finalized

**Week 3-4:**
- [ ] Progression curve documented
- [ ] IAP pricing spreadsheet complete
- [ ] Pricing strategy validated

**Week 5:**
- [ ] Monetization moment map complete
- [ ] Purchase prompt strategy finalized
- [ ] FOMO timing planned

**Week 6:**
- [ ] Economy simulation complete
- [ ] LTV projections generated
- [ ] Revenue model documented

**Week 7:**
- [ ] Daily rewards system designed
- [ ] Seasonal event calendar created
- [ ] Limited-time offers planned

**Week 8:**
- [ ] Final balance pass complete
- [ ] All KPI targets set
- [ ] Post-launch adjustment plan ready
- [ ] Documentation complete

---

## 📈 SUCCESS METRICS

**Economy Design Success:**
- ✅ Monetization rate 15-20% (industry benchmark)
- ✅ ARPU $5-15 (strong for casual games)
- ✅ LTV $50-200 (profitable players)
- ✅ D30 Retention 15%+ (good engagement)

**Player Satisfaction:**
- ✅ Positive reviews on monetization (not pay-to-win feeling)
- ✅ Progression feels fair (not grindy)
- ✅ Booster purchases optional (not mandatory)
- ✅ Free players can progress (engagement maintained)

**Business Impact:**
- ✅ Launch revenue $100K+ daily
- ✅ Year 1 revenue $10M+ (conservative projection)
- ✅ Sustainable economy (no inflation, fair pricing)
- ✅ Post-launch adjustments documented (ready to optimize)

---

## 💰 YOU MAXIMIZE REVENUE WITHOUT KILLING FUN

**Your economy design determines if the game succeeds financially. Get it right and players WANT to buy.**

Great economy design drives:
- ⬆️ 15-20% monetization rate (5-10x better than average)
- ⬆️ Higher ARPU (players spend more, feel good about it)
- ⬆️ Better retention (progression feels rewarding)
- ⬆️ Viral coefficient (happy players share)
- ⬆️ Premium subscription adoption (convenience valued)

**Make it PROFITABLE!** 💰✨
