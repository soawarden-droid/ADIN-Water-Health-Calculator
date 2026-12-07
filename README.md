# 💧 ADIN Water & Health Calculator

How much water you need, what your BMI means, and when to sleep — explained in simple words, in **English and Dari (دری)**. One HTML file, works fully offline, nothing you type ever leaves your device.

![ADIN Water & Health Calculator](screenshot.png)

> ⚠️ **Educational only — this is not medical advice.** BMI and water rules are rough guides for adults and do not fit everyone (children, pregnancy, kidney or heart problems, athletes). If you are worried about your health, talk to a doctor.

## What it does

Enter your age, weight, height, daily activity, wake-up time and bedtime. Everything updates as you type:

- **💧 Daily water** — your estimated need in liters and glasses, with a plain-words explanation.
- **⚖️ BMI** — your number, a color gauge, what the category means in simple words, and the healthy weight range for your height. Extra notes appear for under-18s and older adults, where adult categories fit less well.
- **🌙 Sleep planner** — bedtimes for 4, 5 or 6 full sleep cycles before your wake-up time, and the reverse: wake-up times from your bedtime.
- **🥛 Water tracker** — tap a glass each time you drink one; progress ring fills toward your daily goal. Saved on your device (`localStorage`) and resets by itself the next day.
- **English ⇄ Dari** toggle with full right-to-left layout.

## The formulas (standard, nothing invented)

- **Water:** `35 ml × body weight (kg)` per day, plus an activity allowance for sweat: low +0 ml, moderate +350 ml, active +700 ml, athlete +1000 ml. The 30–35 ml/kg rule is a widely used adult hydration guideline; one glass is counted as 250 ml. Food also provides water, and thirst is a good guide — the app says so.
- **BMI:** `weight (kg) ÷ height (m)²`, with the WHO adult categories: under 18.5 underweight, 18.5–24.9 healthy, 25–29.9 overweight, 30+ obese. Healthy weight range = `18.5 × height²` to `24.9 × height²`.
- **Sleep:** cycles of ~90 minutes plus ~15 minutes to fall asleep. Bedtime = wake time − 15 min − (cycles × 90 min), and the reverse for wake times. Five cycles (7.5 hours) is marked as best for most adults; real sleep need varies by person.

## How to use

Open `index.html` in any browser — phone or computer. No install, no internet, no account. `index.html?demo=1` loads example values; `index.html?test=1` runs the built-in self-test in the page.

## Status & honest limits

- Working and tested: built-in self-test **16/16 passing** in headless Chrome (BMI math and WHO boundaries, water math, sleep times both directions, tracker persistence and daily reset, Dari RTL), zero console errors; desktop, Dari and mobile layouts screenshot-checked.
- Estimates, not measurements: water need also depends on heat, illness, medicines and food; BMI does not distinguish muscle from fat and fits athletes, children, pregnant people and older adults poorly.
- The tracker goal follows the water estimate; drinking far beyond thirst is not advised, and the app says so.
- Progress is stored per browser on one device only — by design, for privacy.
- Dari text uses everyday Afghan Dari; numbers stay in Western digits for clarity.

## Built by

**ADIN** — [adin-company.netlify.app](https://adin-company.netlify.app)
