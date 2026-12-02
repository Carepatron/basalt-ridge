<div align="center">

# Set up your practice in one click

</div>

Every week, practitioners move to Carepatron from our competitors: the practice management and EHR platforms that most therapists and health practitioners use today. Years of their work live in those systems: clients, notes, appointments, insurance details, and how the practice is set up. Moving all of it by hand is slow and stressful.

**Build the tool that moves it for them.** A practitioner enters the login details for their old platform, and AI moves their whole practice into Carepatron.

**The goal: any platform, every record, zero errors.** Point it at a platform it has never seen, and the whole practice arrives in Carepatron exactly right: every client, appointment, note, policy and setting. Nothing missing, nothing duplicated, nothing a practitioner has to fix by hand.

That's close to impossible, and we know it. We don't expect you to get all the way there. We want to see how close you can get, how you know, and what you'd do about the rest. How you get there is up to you.

## Getting close

- **Platforms it's never seen.** Start with our biggest competitors (working out which those are is part of the job), but don't stop there. Show it working on at least one platform you didn't build it for.
- **Prove it.** Compare what arrived with what was in the old platform, and give us your numbers for each platform.

## Where practices come from

Our competitors' platforms. Sign up for trials of the ones you use, and set up a practice in each: clients, appointments, notes, insurance and settings. Most of them offer a free trial.

> [!WARNING]
> Use made-up people and details only. Never put real client information into a trial account, or through your tool.

## Where they go

This repo has a mock of Carepatron, with a web app and a JSON API. It starts empty, like a practitioner's account on their first day. Your tool moves the practice into it, and everything it moves is kept in a SQLite database, so you can show exactly what came across and that it's right.

<img src="docs/app.png" alt="The mock Carepatron, showing its demo practice" width="100%">

You'll need Node.js 24 or later:

```bash
cd carepatron
npm install
npm start
```

Then open [localhost:4000](http://localhost:4000) and sign in as the practice owner:

| Email | Password |
| --- | --- |
| `you@practice.example` | `carepatron` |

`npm run demo` opens a practice that's already set up, at [localhost:4001](http://localhost:4001), so you can see one with real work in it. The mock's [README](carepatron/README.md) covers its API and database.

## What to send us

1. **Your code** in a new private GitHub repository: clone this one, push it there, and invite [@davidpene](https://github.com/davidpene). Please don't fork it, because forks of a public repo are public too.
2. **A README** covering how to run it (including any API keys it needs), how it works, the choices you made, and how close you got: your numbers for each platform, and how you measured them.
3. **A short video** (Loom or similar) explaining the most important parts of your submission and the decisions made.
4. **A few notes:** what stands between your tool and 100%, what you'd do with more time, how long it took, and how you found it.

Then reply to the email this came with, with links to your repo and video.

## Good to know

- Use any language, framework, model or provider. AI coding tools are welcome; we use them every day.
- If something isn't clear, make a sensible call and tell us what you assumed.
- An honest 90% you can show us beats a 100% you can't.
- Spend as long as feels right. The goal is there to stretch you, not to take over your life.

<br>

<p align="center"><sub>Everyone in the mock is made up. Any resemblance to real people is a coincidence.</sub></p>
