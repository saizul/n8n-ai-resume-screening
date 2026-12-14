# AI Resume Screening & Interview Scheduling — CV Parsing, Explainable Scoring and Interview Automation with n8n

Five connected n8n workflows screen up to three CVs against a job description in under a minute. AI turns each CV into a structured profile and fills a fixed scoring rubric with evidence, plain rules add flags it cannot override (employment gaps, short tenures, missing must-have skills), and the planner proposes real interview slots with tailored questions, invitations and polite declines. A custom web UI with PDF upload runs on the same workflows.

**Live demo (web UI):** https://n8n.saizul.com/webhook/hr-screening  
**n8n form version:** https://n8n.saizul.com/form/demo-hr-screening  
**Case study:** https://saizul.com/project/?id=ai-resume-screening

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

![Result in the web UI](screenshots/ui-result.webp)

## The problem

Small HR teams and agency recruiters read every CV by hand. A single job post in Bangladesh can bring hundreds of applications, screening is inconsistent from one person to the next, good candidates wait a week for a reply, and nobody can explain why one CV was rejected. Most of the first-round work, reading, matching and scheduling, follows rules that can be automated, while the hiring decision stays with a person.

## Architecture

```mermaid
flowchart LR
  S0["CVs + job post<br/><small>web UI · PDF · form · email</small>"]
  S1["Mask + validate<br/><small>emails/phones hidden · rate limit</small>"]
  S2["SW1 · Parse CV<br/><small>AI · one run per candidate</small>"]
  S3["SW2 · Score vs job<br/><small>AI rubric + rule flags</small>"]
  S4["Rank shortlist<br/><small>rules · top 2 · talent pool</small>"]
  S5["SW3 · Interview plan<br/><small>slots · questions · emails</small>"]
  S6["ATS / Sheets<br/><small>Calendar + Gmail in production</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
  S5 --> S6
```

## Workflows (5)

| Workflow | What it does |
|---|---|
| Main · Pipeline + web UI + API | Serves the custom web UI (GET), answers its JSON API (POST), masks contact details, applies an hourly and daily limit, runs SW1 and SW2 once per candidate, ranks the shortlist and calls SW3. |
| SW1 · Parse CV | A fast free model extracts name, skills, roles with dates, education and languages into a fixed JSON shape; code cleans numbers, dates and duplicates. |
| SW2 · Score vs job | The AI fills a five-line rubric (must-have skills 40, experience 25, nice-to-have 15, education 10, communication 10) with quoted evidence; code recomputes the total and adds rule flags for gaps, short tenures and missing must-have keywords. |
| SW3 · Interview plan + emails | Code proposes real Sunday-Thursday slots in Dhaka without double booking; the AI writes six tailored questions per shortlisted candidate, the invitation with those slots, polite declines and a panel brief. |
| Form entry | The public n8n form version; it hands the answers to the main pipeline and shows the result page. |

## Screenshots

![ui result](screenshots/ui-result.webp)

![ui input](screenshots/ui-input.webp)

![wf main](screenshots/wf-main.webp)

![wf sub1 parse](screenshots/wf-sub1-parse.webp)

![wf sub2 score](screenshots/wf-sub2-score.webp)

![wf sub3 interview](screenshots/wf-sub3-interview.webp)

![wf form](screenshots/wf-form.webp)

## Try the demo

1. Open the web UI and press Load sample data (a fictional Laravel job and three fake CVs), or upload your own PDF CVs.
2. Press Screen candidates and watch the four steps: parse, score, rank and plan.
3. Read each score line by line with the evidence, then copy an invitation or decline email.

## What it changes

- First-round screening in about a minute instead of an afternoon
- Every score is explainable line by line, so rejections can be justified
- Contact details are masked before the AI sees a CV, and protected attributes are ignored
- In production: CVs from Gmail, a careers page or LinkedIn; results to Google Sheets or an ATS; invites through Gmail and Google Calendar

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: `openai/gpt-oss-120b` and `openai/gpt-oss-20b` on Groq, `:free` NVIDIA Nemotron models on OpenRouter as the fallback.
2. Import the JSON files from `workflows/` **in this order**:
   - `workflows/sub1-parse-cv.json` — CS5 · Resume screening · 1 Parse CV into a profile (AI)
   - `workflows/sub2-score-vs-job.json` — CS5 · Resume screening · 2 Score against the job (AI rubric + rules)
   - `workflows/sub3-interview-plan.json` — CS5 · Resume screening · 3 Interview plan, slots and emails (AI)
   - `workflows/main-pipeline-ui-api.json` — CASE 5 · AI Resume Screening & Interview Scheduling (public demo · main)
   - `workflows/form-entry.json` — CS5 · Resume screening · Form entry (public n8n form)
3. Open every HTTP Request / AI node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow, point each *Execute Workflow* node at the imported sub-workflow, and in the form entry point it at the main workflow (n8n gives imported workflows new ids).
5. In `ui/index.html` (also embedded in the main workflow's *Serve the web UI* node) change the `API` constant to your own n8n host.
6. Activate the sub-workflows, then the main workflow and the form entry. Open `https://YOUR-N8N/webhook/hr-screening` for the web UI.

Why a separate form entry? n8n does not allow a Form Trigger and *Respond to Webhook* nodes in one workflow, so the main workflow serves the web UI and API and the form lives in its own small workflow.

Every public entry point keeps an hourly and daily rate limit (`$getWorkflowStaticData`) and validates input. All sample data is fake.

## FAQ

**Does the AI decide who gets hired?**  
No. It parses and scores CVs and drafts emails. The shortlist is ranked by rules you can read, and a person approves every invite and decline before it is sent.

**Is it fair to candidates?**  
Emails and phone numbers are masked before any AI call, the model is told to ignore name, gender, age, religion, photo and address, and every point in the score must quote evidence from the CV.

**Can it read PDF CVs?**  
Yes. The web UI extracts the text in your browser. In production, an n8n workflow reads attachments from Gmail or a careers form, including scanned CVs through OCR.

**Can it connect to our ATS and calendar?**  
Yes. The production version writes candidates to Google Sheets, Zoho Recruit, Workable or any ATS with an API, books slots in Google Calendar and sends emails from Gmail.

**How many CVs can it handle?**  
The public demo takes three to protect the free AI quota. A production setup processes every application as it arrives, in batches or one by one.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your own systems? See https://saizul.com/ai-automation-services/ or get in touch at https://saizul.com/contact/.

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
