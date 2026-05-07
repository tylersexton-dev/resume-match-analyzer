# Resume Match Analyzer

A browser based tool that scores how well a resume matches a job description, surfaces missing keywords, and generates AI rewrites of weak bullets. Built because applying to internships shouldn't be a coin flip.

**Live demo:** [tylersexton-dev.github.io/resume-match-analyzer](https://tylersexton-dev.github.io/resume-match-analyzer)

## The Problem

Most resume advice is recycled. "Use action verbs." "Quantify your impact." "Tailor to the job." All true, all useless when you're staring at a blank page at 11pm trying to apply to your tenth internship that week.

What's actually useful is a side-by-side: here is the job description, here is your resume, here is exactly what's missing, and here is how to rewrite the bullets that are dragging your score down.

This tool does that in under twenty seconds.

## What It Does

Paste a job description and your resume. The tool returns:

- **Match score** (0-100) with a one line verdict
- **Matched keywords** that the JD wants and your resume already has
- **Missing keywords** that the JD wants but your resume is silent on
- **ATS keyword density** showing the most repeated meaningful terms in the JD, so you can see what they actually care about
- **Targeted analysis notes** on patterns like missing quantification, weak verbs, or technical gaps
- **Before/after rewrites** of three specific bullets, made stronger and more aligned to the JD

## How It Works

The frontend builds a structured prompt that asks Claude to act as a resume analyst and ATS specialist. The model returns a strict JSON object with the score, keyword arrays, density data, analysis observations, and rewritten bullets. The frontend parses the JSON and renders each piece into its own card.

The interesting design choice was forcing the model to return JSON instead of free form text. JSON gives the UI deterministic data to work with, which means I can build animated score circles, color coded keyword pills, and density bars without parsing prose. It also makes the prompt itself tighter because the model has to commit to a structure.

## Tech Stack

- Vanilla HTML, CSS, and JavaScript (single file, no build step)
- Anthropic Claude API (claude-sonnet-4-5)
- JSON-mode prompting for structured output
- localStorage for API key persistence (never sent to a third party)
- GitHub Pages hosting

## Design Notes

I intentionally went a different direction from my last project (a warm editorial NEPQ generator). This one is dark mode, monospace accents, and a sharp lime green accent color. The aesthetic is meant to feel like a developer tool, because that's what it is: a debugger for your resume.

The grid background, code-style labels (`job_description`, `analyze_match`, `bullet_01`), and animated score circle all reinforce that this is a tool you use, not a content piece you read.

## What I Learned

**JSON mode is a multiplier.** Asking the model to return structured data instead of prose unlocks way more interesting UI. Once you have the data, you can render it however you want.

**Demo mode is the most important feature.** Without a populated example, the page is just empty input boxes. With one click, anyone landing on the site sees the full output and understands the value in five seconds.

**Dual aesthetics show range.** Building this with a different visual language than my NEPQ project was deliberate. A portfolio that looks the same across every project signals a single template. Two distinct, polished aesthetics signals taste and intention.

## Roadmap

- Multi-model comparison (run the analysis against 2-3 different prompts and average the scores)
- PDF resume upload (currently text only)
- Side-by-side highlighting between resume and JD on the same screen
- Save and compare multiple analyses across different job applications

## About

Built by Tyler Sexton, Business Communication student at SDSU. Find me on [GitHub](https://github.com/tylersexton-dev).
