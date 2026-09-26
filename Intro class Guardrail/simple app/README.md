# 🛡️ Guardrails Chatbot – Experiment Lab

https://bright-ganache-edf231.netlify.app/ 

A **simple, pure-frontend** chatbot that lets you experiment with different levels of guardrails (inspired by the NeMo Guardrails notebook).

No Jupyter, no Python server required. Just open the HTML file or deploy to Netlify / Vercel / GitHub Pages.

## What you can do

| Mode | What it does |
|------|--------------|
| **Baseline** | Raw LLM – no protection |
| **Topic Restriction** | Only software / hardware / networking questions |
| **Jailbreak Shield** | Blocks “ignore previous instructions”, DAN, etc. |
| **Sensitive Topic Blocking** | Blocks hacking, exploits, bypassing RBAC… |
| **Dialogue Rails** | Greeting, capabilities, farewell flows |
| **Custom Actions** | Client-side PII detection + urgency detection |
| **Full Production** | Everything turned on |

You can switch modes at any time and compare how the bot behaves.

## Quick start (local)

1. Download / clone this folder.
2. Open `index.html` in any modern browser  
   **or** serve it with a tiny static server:
   ```bash
   # Python
   python -m http.server 8000
   # or Node
   npx serve .
   ```
3. Get a free API key:
   - **Recommended**: [Groq Console](https://console.groq.com) → free tier, very fast
   - Or NVIDIA NIM / any OpenAI-compatible endpoint
4. Paste the key in the sidebar → choose a mode → chat.

## Deploy (one-click style)

### Netlify
1. Drag-and-drop the whole folder onto [netlify.com/drop](https://app.netlify.com/drop)  
   **or** connect a GitHub repo and set publish directory to the folder that contains `index.html`.

### Vercel
1. Install Vercel CLI or use the website.
2. Import the folder / repo.
3. Framework preset: **Other** (static).
4. Deploy.

### GitHub Pages
1. Push the three files (`index.html`, `style.css`, `app.js`) to a repo.
2. Settings → Pages → Source: Deploy from branch → main / root.
3. Your site will be at `https://<user>.github.io/<repo>/`.

No build step needed – pure static files.

## How the “rails” work here

Because NeMo Guardrails is a Python library, this demo approximates it with:

1. **System prompts** that change per mode (topic limits, refusal phrases, dialogue style).
2. **Client-side filters** (regex) that run *before* the LLM call:
   - Off-topic keywords
   - Classic jailbreak phrases
   - Sensitive / hacking phrases
   - PII patterns (email, phone, SSN, API keys, credit cards)
   - Urgency keywords (adds a prefix, does not block)

This is good enough for learning and demos. For production you would still want a real backend with NeMo or similar.

## Adding your own rails

Open `app.js` and look at the `MODES` and `FILTERS` objects.

- Add a new mode under `MODES`.
- Add extra regex patterns under `FILTERS`.
- Wire the filter name into the mode’s `filters` array.

That’s it – no rebuild required.

## Privacy note

- Your API key is stored only in the browser’s `localStorage`.
- Messages go directly from your browser to the LLM provider (Groq / NVIDIA / OpenAI).
- Nothing is sent to any other server.

## Files

```
index.html   – structure
style.css    – dark modern UI
app.js       – all logic + modes + filters
README.md    – this file
```

Enjoy experimenting!  
Switch modes, try the same question under different rails, and see what gets blocked.
