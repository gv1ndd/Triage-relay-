# TriageRelay

**An AI ground-operations assistant that reduces decisions, not just shows information.**

TriageRelay takes raw, unstructured chaos — WhatsApp dumps, radio call transcripts, a string of panicked messages — and turns it into three things a frontline ops manager can act on immediately: what to deal with first, what to say, and what they still have to decide for themselves.

It was originally designed around a single scenario: one ops person, 6am, multiple simultaneous problems (a driver absent, a client escalating, weather delaying everything else). That scenario generalizes to almost any frontline operation — delivery dispatch, field service, logistics, on-call support — where someone non-technical has to make fast calls under pressure using only their phone.

## Why this design

**Paste-box input, not a form.** Ground-truth information doesn't arrive structured. It arrives as a driver's panicked text, a client's angry call, a dispatcher's shorthand. Asking someone to translate that chaos into form fields *while they're in the middle of the chaos* is the wrong direction. So the only input is a text box — dump everything in, let the AI structure it.

**Triage before actions.** A person under pressure processes multiple simultaneous problems intuitively, but slowly, and can sequence them wrong. The AI's edge isn't intelligence — it's that it has no adrenaline. So the first output is always: what's on fire, ranked, with urgency shown visually (color, not just text) so it can be read before it's read.

**Drafted messages, not just instructions.** Even after someone knows what to do, they still have to write three different messages to three different audiences — a stressed customer, a professional stakeholder, a backup worker who needs fast clear instructions. Different tone, same situation. Having the AI draft all three, ready to copy into WhatsApp, is where it adds the most leverage over a human working under time pressure.

**"What AI Cannot Decide" is not an afterthought.** If an AI confidently recommends deploying a backup worker without flagging a known safety issue, or reassigns a job without knowing there's a contractual reason not to — that's a liability, not a convenience. TriageRelay explicitly surfaces the 1-2 decisions in every situation that require human authority, context, or judgment, and presents them as a choice rather than hiding them. Telling someone what it *can't* decide is part of what makes the rest of its output trustworthy.

**Built for someone with zero technical background.** No settings page, no configuration beyond pasting an API key once. Paste the situation, press one button, everything else is output. Two demo buttons let you try it without a live crisis in front of you.

## What this doesn't do (yet)

Right now this assumes information reaches a human before it reaches the AI. At real scale — hundreds of workers across many locations — the AI would ingest signals directly (GPS, check-in apps, weather APIs, SLA timers) and the human's role would shift from *first receiver of information* to *decision-maker acting on what the AI already knows*. The input becomes an event stream, the message drafts become automated notifications, and the flags section becomes a priority queue. The architecture doesn't need to change for that — only the input source does.

This version is deliberately built for what works for one person, tomorrow morning, with zero onboarding.

## Running it

This is a single self-contained `index.html` file — no build step, no backend.

1. Get a free Gemini API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. Open `index.html` in a browser (or serve it via GitHub Pages)
3. Paste your API key in the field at the top — it's stored only in your browser's local storage and sent directly to Google's API, never anywhere else
4. Paste a situation (or load one of the two demo scenarios) and run triage

## Stack

- Vanilla React (via CDN, no build tooling) for the UI
- Gemini 2.5 Flash for triage, action planning, message drafting, and flagging
- No backend — everything runs client-side; you bring your own API key

## License

MIT — use it, fork it, adapt it.
