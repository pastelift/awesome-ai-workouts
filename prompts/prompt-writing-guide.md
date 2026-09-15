# How to Get Better Workout Plans from AI

Most bad AI workout plans aren't the AI's fault — they're the prompt's fault. "Give me a workout plan" gets you a generic workout plan. Here's how to get one built for *you*.

## 1. Give it your stats

The AI can't program for a body it knows nothing about. Always include:

- **Training experience** — true beginner, 1 year, 5 years. This changes everything.
- **Days per week + session length** — be honest about your real schedule, not your aspirational one.
- **Equipment** — "full gym" vs "dumbbells and a bench" produces completely different programs.
- **Current numbers** — best lifts, recent 5K time, whatever's relevant. Numbers let it calculate your working weights instead of guessing.
- **Injuries and limitations** — bad knees, no pull-up bar, hotel-room ceilings. Constraints make programs better, not worse.

## 2. Ask for a progression scheme

A list of exercises isn't a program. A program tells you how it gets harder. Always ask for one explicitly:

> "Include a progression scheme: exactly when to add weight or reps, and what to do when I stall."

If the plan doesn't say how week 6 differs from week 1, it's not finished — ask a follow-up.

## 3. Ask for RPE or RIR targets

"3x10" means nothing without intensity. Ask for RPE (rate of perceived exertion, 1-10) or RIR (reps in reserve) on working sets. It turns vague sets into actual training.

## 4. Demand specificity on the boring stuff

Rest times. Warm-up sets. What to do on a deload. Exercise substitutions if equipment is taken. The difference between a plan you follow and a plan you abandon is usually in these details.

## 5. Iterate — it's a conversation, not a vending machine

Your first output is a draft. The magic prompts are follow-ups:

- "Make day 2 shorter — I only have 40 minutes Thursdays."
- "Swap barbell rows for something easier on my lower back."
- "I stalled on bench in week 5. Adjust weeks 6-8."
- "Explain why you programmed Romanian deadlifts on leg day."

Every prompt in this repo is a starting point. The follow-ups are where it becomes *your* program.

## 6. Sanity-check the output

AI is confident even when it's wrong. Red flags:

- Volume jumps of 50%+ week to week
- Max-effort lifts programmed for true beginners
- No rest days, or the same muscle hammered daily
- Exercises that don't match your equipment

When in doubt, ask it: "Is this too much volume for an intermediate lifting 4x/week?" It'll usually correct itself.

## The universal template

If you ever want to write your own prompt from scratch, this structure works for any goal:

```
Act as a [STRENGTH / HYPERTROPHY / RUNNING / MOBILITY] coach.

My details:
- Experience: [X]
- Schedule: [X DAYS/WEEK, X MINUTES PER SESSION]
- Equipment: [X]
- Current numbers: [X]
- Goal: [SPECIFIC, MEASURABLE — "ADD 20 LBS TO MY SQUAT IN 12 WEEKS", NOT "GET FIT"]
- Injuries/limitations: [X]

Build me an [X-WEEK] program.
Requirements:
- [STRUCTURE YOU WANT — E.G. UPPER/LOWER SPLIT, 3 RUNS + 2 LIFTS]
- Exact exercises with sets x reps, rest times, and RPE/RIR targets
- A progression scheme: how it gets harder each week, and what to do on a stall
- Warm-up and deload guidance
- Output as [DAY-BY-DAY TEMPLATES / A WEEKLY TABLE] I can take to the gym

Keep it practical. No motivational filler.
```

Fill in the brackets, paste it in, iterate with follow-ups — and when the plan is dialed in, paste it into [PasteLift](https://pastelift.com) so you never have to retype a workout again.
