# CXC study tutor

An AI tutor for **Year 10 students in the Cayman Islands** who are sitting **CSEC (CXC) exams early**. Pick a subject and a syllabus topic, then ask for a step-by-step lesson, a worked example, a simpler explanation, a quiz, an exam-style question or revision notes. The tutor is powered by Claude, made by Anthropic.

It is a single web page. There is nothing to install and no server to run.

## What it does

- **Teaches to the CSEC syllabus** in short sentences and plain words, defining each new term.
- **Uses the same lesson pattern every time:** the big idea, step by step, a worked example, common mistakes, then a "your turn" question that it marks for you.
- **Highlights the key rule or formula** in yellow so it stands out.
- **Checks its working.** It is told to check every calculation a second way, to say when it is unsure, and never to invent past-paper questions or mark schemes. Practice questions are labelled "exam-style".
- **Uses local context** where it helps: CI$ for money, Cayman and Caribbean places, British spelling and metric units.
- **Remembers your lesson** on this device, so you can close the page and carry on later.
- Works on a laptop or a phone, in light or dark mode.

## Subjects and topics

| Subject | Topics |
|---|---|
| **Mathematics** | Number theory and computation · Consumer arithmetic · Sets · Measurement · Statistics · Algebra · Relations, functions and graphs · Geometry and trigonometry · Vectors and matrices |
| **English A** | Reading comprehension · Summary writing · Grammar, punctuation and spelling · Letters, reports and emails · Short story writing · Descriptive writing · Argumentative essays · Paper 1 multiple choice skills |
| **Integrated Science** | Cells and reproduction · Food and nutrition · Transport systems in plants and humans · Respiration and air pollution · Excretion, senses and coordination · Electricity and lighting · Temperature control and ventilation · Machines and movement · Acids, bases and mixtures · Metals and non-metals · The solar system · Soil, water and the environment · Fossil fuels and alternative energy · Forces |
| **Social Studies** | The family · Social groups and institutions · Government and elections · Population and human resources · Physical resources and sustainable development · Regional integration and CARICOM · Tourism · Consumer affairs · Communication |

You can also type **any topic** into the box under the topic list.

## How to run it

**Option 1: open the file.** Download or clone this repository, then double-click `index.html`. It opens in your browser. Keep the `vendor` folder next to `index.html`, because the page loads its helper files from there.

**Option 2: GitHub Pages (a free website link).** In your repository on GitHub, go to **Settings → Pages**, set **Source** to "Deploy from a branch", pick the `main` branch and the `/ (root)` folder, and save. After a minute your tutor is live at `https://<your-username>.github.io/<repository-name>/`.

**Option 3: a local web server** (if your browser blocks option 1). From this folder run `python3 -m http.server 8000`, then open <http://localhost:8000>.

## Setting up your API key

The tutor needs an **Anthropic API key** to talk to Claude. Each person uses their own key, so nothing is shared.

1. Sign in at the [Anthropic Console](https://console.anthropic.com/) and add some credit under **Billing**. A parent, guardian or teacher may need to do this, because it needs a payment card.
2. Go to **Settings → API keys** and create a key. It starts with `sk-ant-`.
3. Open the tutor. The **Connect the tutor to Claude** box appears the first time. Paste your key and press **Save**. You can change it later with **API key and settings** at the bottom of the left panel.

**Keeping your key safe**

- The key is saved only in your browser on your own device (in `localStorage`) and is sent only to `api.anthropic.com`.
- **Never put your key in any file in this repository.** Anyone who sees a key can spend its credit.
- Don't save your key on a shared or school computer. If you do, press **Remove key** when you finish.
- If a key is ever leaked, delete it in the Anthropic Console and make a new one.
- Setting a monthly spend limit in the Console is a good idea.

## Choosing a model

In **API key and settings** you can pick which Claude model the tutor uses:

| Model | Best for |
|---|---|
| **Claude Opus 5.5** (default) | The most careful and accurate, especially for maths working. |
| **Claude Sonnet 5.5** | Faster and about half the cost. Good for English A and Social Studies. |
| **Claude Haiku 5.5** | The cheapest. Fine for quick revision notes, less careful on hard maths. |

A typical lesson answer costs a few cents or less. See [Anthropic's pricing page](https://www.anthropic.com/pricing) for current prices.

## If something goes wrong

| Message | What to do |
|---|---|
| "Your API key was not accepted" | Check the key in **API key and settings**. Make sure you copied all of it. |
| "The Anthropic account has run out of credit" | Add credit in the Anthropic Console under **Billing**. |
| "Too many questions in a short time" | Wait a minute and ask again. |
| "That model wasn't found for your account" | Pick a different model in **API key and settings**. |
| "The tutor's files didn't load" | Make sure the `vendor` folder is next to `index.html`, or use option 3 above. |

## Files

```
index.html                  The whole tutor: layout, subjects, teaching rules and chat
vendor/anthropic-sdk.min.js Anthropic's official JavaScript SDK (v1.20.0), bundled for the browser
vendor/marked.min.js        Turns the tutor's Markdown into formatted text (marked v12.0.2)
vendor/purify.min.js        Cleans that text so it is safe to show (DOMPurify v3.5.0)
vendor/LICENSE-*            Licences for the three libraries above
```

To change the subjects, topics or teaching style, edit the `SUBJECTS`, `MODES` and `RULES` sections near the top of the script in `index.html`.

## A note on accuracy

The tutor is a study aid, not a replacement for your teacher. It can still make mistakes. Always compare what it says with your class notes and the official syllabus on the [CXC website](https://www.cxc.org/).

## Licence

The bundled libraries keep their own licences (see the `vendor` folder). Add a licence for your own code if you want others to reuse it; [choosealicense.com](https://choosealicense.com/) explains the options.
