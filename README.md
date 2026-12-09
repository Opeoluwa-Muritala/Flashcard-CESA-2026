# Flashcard App

A web app that turns a topic, your own questions or a PDF into flashcards. You flip each card, mark yourself right or wrong, and finished decks are saved in your browser.

Built for CESA Unilorin Build Labs: **Ship Your First AI Web App in Flask**.

- **Frontend:** `templates/index.html` (what you see)
- **Backend:** `app.py` (Flask: reads your input, calls the AI model, checks the reply)
- **AI model:** a free model hosted by Groq

## What you need

- Python 3 from [python.org](https://www.python.org). Check it: `python3 --version` (Mac/Linux) or `py --version` (Windows).
- A code editor, such as VS Code.
- Internet.
- A free Groq account at [console.groq.com](https://console.groq.com).

## Step 1: Create the folder

Open a terminal where you keep your projects.

**Mac or Linux**

```bash
mkdir flashcard-app
cd flashcard-app
mkdir templates
python3 -m venv venv
source venv/bin/activate
```

**Windows PowerShell**

```powershell
mkdir flashcard-app
cd flashcard-app
mkdir templates
py -m venv venv
venv\Scripts\activate
```

Your prompt now starts with `(venv)`. Keep this terminal open for every step. Open the `flashcard-app` folder in your editor.

## Step 2: Get your Groq key

1. Sign up at [console.groq.com](https://console.groq.com) and create an API key. Copy it.
2. Set it in the same terminal. Replace `paste-your-key` with your key.

**Mac or Linux**

```bash
export API_KEY="paste-your-key"
```

**Windows PowerShell**

```powershell
$env:API_KEY="paste-your-key"
```

Keep your key private: never put it in the code or upload it to GitHub. The key only lasts for this terminal. If you open a new one, set it again.

## Step 3: Install the packages

Create `requirements.txt` in `flashcard-app` and paste this:

```text
flask
groq
gunicorn
pypdf
```

Then install them:

```bash
pip install -r requirements.txt
```

## Step 4: Create app.py

Create `app.py` in `flashcard-app`, next to `requirements.txt`, and paste this. Python cares about indentation, so paste it exactly.

```python
import os
import json
from flask import Flask, request, jsonify, render_template
from groq import Groq, APIConnectionError, APIStatusError
from pypdf import PdfReader

app = Flask(__name__)
app.config["MAX_CONTENT_LENGTH"] = 5 * 1024 * 1024  # 5 MB upload limit

API_KEY = os.environ.get("API_KEY")
MODEL = os.environ.get("MODEL", "openai/gpt-oss-20b")
client = Groq(api_key=API_KEY) if API_KEY else None

MAX_CHARS = 6000  # keeps requests small and fast on the free tier


def error(message, status):
    return jsonify({"error": message}), status


@app.errorhandler(413)
def too_large(_):
    return error("That file is larger than 5 MB.", 413)


@app.route("/")
def home():
    return render_template("index.html")


def build_prompt(mode, text):
    format_hint = '[{"question": "...", "answer": "..."}]'
    if mode == "questions":
        return (
            "Turn each question below into one study flashcard. Keep the question "
            "exactly as written on the front, and give a short, correct answer on the "
            "back. Use at most 10 cards. Reply ONLY with a JSON list like "
            f"{format_hint}. No extra text.\n\n" + text[:MAX_CHARS]
        )
    source = "the topic below" if mode == "topic" else "the notes below"
    return (
        f"Create 5 study flashcards about {source}. Reply ONLY with a JSON list like "
        f"{format_hint}. No extra text.\n\n" + text[:MAX_CHARS]
    )


@app.route("/generate", methods=["POST"])
def generate():
    if client is None:
        return error("API_KEY is not set. See the README, Step 2.", 500)

    mode = request.form.get("mode", "topic")

    if mode == "pdf":
        upload = request.files.get("pdf")
        if not upload:
            return error("Choose a PDF first.", 400)
        try:
            reader = PdfReader(upload.stream)
            text = "\n".join(page.extract_text() or "" for page in reader.pages).strip()
        except Exception:  # pypdf raises several error types for bad files
            return error("Could not open this PDF. Try another file.", 400)
        if not text:
            return error("No text found in this PDF. It may be a scanned image.", 400)
    else:
        text = request.form.get("text", "").strip()
        if not text:
            return error("Please enter some text first.", 400)

    try:
        completion = client.chat.completions.create(
            model=MODEL,
            messages=[{"role": "user", "content": build_prompt(mode, text)}],
            timeout=30,
        )
    except APIConnectionError:
        return error("Could not reach Groq. Check your internet connection.", 502)
    except APIStatusError as e:
        return error(f"Groq returned status {e.status_code}: {e.message}", 502)

    reply = completion.choices[0].message.content or ""
    try:
        cards = json.loads(reply[reply.index("["): reply.rindex("]") + 1])
    except ValueError:
        return error("Could not read the cards. Generate again.", 500)

    valid = [c for c in cards if isinstance(c, dict) and "question" in c and "answer" in c]
    if not valid:
        return error("No usable cards came back. Generate again.", 500)

    return jsonify(valid[:10])


if __name__ == "__main__":
    app.run(debug=True)
```

## Step 5: Create templates/index.html

Create `index.html` inside the `templates` folder and paste this. The page loads its fonts from Google, so the first load needs internet.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Flashcards</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible:wght@400;700&family=Source+Serif+4:wght@400;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --paper: #F6F7F4;
      --ink: #1B2430;
      --pencil: #6B7585;
      --margin: #C8453B;
      --pass: #2F7D5B;
      --card: #FFFFFF;
      --rule: #DCE1E8;
      --focus: #4A7BD0;
    }
    *, *::before, *::after { box-sizing: border-box; }
    [hidden] { display: none !important; }

    body {
      margin: 0;
      background: var(--paper);
      color: var(--ink);
      font-family: "Atkinson Hyperlegible", system-ui, sans-serif;
      font-size: 17px;
      line-height: 1.5;
    }
    main {
      max-width: 760px;
      min-height: 100vh;
      margin: 0 auto;
      padding: 32px 20px 40px;
      display: flex;
      flex-direction: column;
    }
    h1, h2 { font-family: "Source Serif 4", Georgia, serif; font-weight: 600; margin: 0 0 16px; }
    h1 { font-size: 2rem; }
    h2 { font-size: 1.25rem; }

    .view { display: none; flex: 1; flex-direction: column; }
    .view.active { display: flex; }

    textarea, input[type="file"] {
      width: 100%;
      font: inherit;
      padding: 12px;
      border: 1px solid var(--pencil);
      border-radius: 6px;
      background: #fff;
      color: var(--ink);
    }
    textarea { min-height: 150px; resize: vertical; }

    button {
      font: inherit;
      padding: 10px 18px;
      border: 1px solid var(--ink);
      border-radius: 6px;
      background: #fff;
      color: var(--ink);
      cursor: pointer;
    }
    button:disabled { opacity: 0.4; cursor: default; }
    button:focus-visible, a:focus-visible, textarea:focus-visible, input:focus-visible, .card:focus-visible {
      outline: 3px solid var(--focus);
      outline-offset: 2px;
    }
    .primary { background: var(--ink); color: #fff; }

    .modes { display: flex; gap: 8px; margin-bottom: 12px; flex-wrap: wrap; }
    .modes button[aria-selected="true"] { background: var(--ink); color: #fff; }
    .field { margin-bottom: 16px; }
    .hint { color: var(--pencil); font-size: 0.95rem; margin: 6px 0 0; }

    .status { min-height: 1.5em; color: var(--pencil); margin: 8px 0 24px; }
    .status.error { color: var(--margin); }

    .deck-list { list-style: none; margin: 0; padding: 0; }
    .deck-list li {
      display: flex; justify-content: space-between; align-items: center; gap: 12px;
      padding: 12px 0; border-bottom: 1px solid var(--rule);
    }
    .deck-list .open {
      background: none; border: none; padding: 0; text-align: left; font: inherit; color: var(--ink); cursor: pointer;
    }
    .deck-list .open strong { font-family: "Source Serif 4", Georgia, serif; font-weight: 600; }
    .meta { color: var(--pencil); font-size: 0.9rem; display: block; }
    .delete { font-size: 0.9rem; padding: 6px 10px; }

    .deck-head {
      display: flex; justify-content: space-between; align-items: baseline; gap: 16px; margin-bottom: 24px;
    }
    .deck-head h2 { margin: 0; overflow-wrap: anywhere; }
    .deck-head a { color: var(--pencil); white-space: nowrap; }

    .card-wrap { flex: 1; display: flex; align-items: center; perspective: 1200px; }
    .card {
      position: relative;
      width: 100%;
      min-height: min(66vh, 520px);
      transform-style: preserve-3d;
      transition: transform 0.6s ease;
      cursor: pointer;
    }
    .card.flipped { transform: rotateY(180deg); }
    .face {
      position: absolute;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 48px 40px 48px 88px;
      background-color: var(--card);
      background-image: repeating-linear-gradient(to bottom, transparent 0 35px, var(--rule) 35px 36px);
      border: 1px solid var(--rule);
      border-radius: 4px;
      box-shadow: 0 6px 18px rgba(27, 36, 48, 0.08);
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
    }
    .face::before {
      content: "";
      position: absolute;
      top: 0;
      bottom: 0;
      left: 64px;
      border-left: 2px solid var(--margin);
    }
    .back { transform: rotateY(180deg); }
    .face p {
      margin: 0;
      font-family: "Source Serif 4", Georgia, serif;
      font-size: clamp(1.4rem, 3.4vw, 2rem);
      line-height: 1.45;
      text-align: center;
      overflow-wrap: anywhere;
      max-width: 100%;
    }

    .actions {
      display: flex; justify-content: center; gap: 12px; flex-wrap: wrap;
      margin-top: 24px; min-height: 52px;
    }
    .actions.is-hidden { visibility: hidden; }
    .actions button { min-width: 140px; padding: 14px 22px; font-size: 1.05rem; }
    .btn-right { border-color: var(--pass); color: var(--pass); }
    .btn-wrong { border-color: var(--margin); color: var(--margin); }

    .score { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; }
    #score-line {
      font-family: "Source Serif 4", Georgia, serif;
      font-size: clamp(2rem, 6vw, 3rem);
      font-weight: 600;
      margin: 0 0 8px;
    }
    #score-sub { color: var(--pencil); margin: 0 0 32px; }

    @media (prefers-reduced-motion: reduce) {
      .card { transition: none; }
    }
  </style>
</head>
<body>
<main>

  <!-- Generate page -->
  <section id="view-generate" class="view active" aria-labelledby="gen-title">
    <h1 id="gen-title">Flashcards</h1>

    <div class="modes" role="tablist" aria-label="Card source">
      <button type="button" role="tab" data-mode="topic" aria-selected="true">Topic</button>
      <button type="button" role="tab" data-mode="questions" aria-selected="false">Questions</button>
      <button type="button" role="tab" data-mode="pdf" aria-selected="false">PDF</button>
    </div>

    <div class="field input-pane" data-mode="topic">
      <label for="topic-text">Topic or notes</label>
      <textarea id="topic-text" placeholder="For example: how a CPU pipeline works"></textarea>
    </div>

    <div class="field input-pane" data-mode="questions" hidden>
      <label for="questions-text">Questions, one per line</label>
      <textarea id="questions-text" placeholder="What is an interrupt?&#10;Why does a stack grow downward?"></textarea>
      <p class="hint">Each question becomes one card, up to 10.</p>
    </div>

    <div class="field input-pane" data-mode="pdf" hidden>
      <label for="pdf-file">PDF file</label>
      <input type="file" id="pdf-file" accept="application/pdf">
      <p class="hint">Up to 5 MB. Scanned PDFs without text won't work.</p>
    </div>

    <button type="button" id="generate-btn" class="primary">Generate cards</button>
    <p class="status" id="gen-status" role="status"></p>

    <h2>Saved decks</h2>
    <ul class="deck-list" id="deck-list"></ul>
  </section>

  <!-- Deck page -->
  <section id="view-deck" class="view" aria-label="Study deck">
    <div class="deck-head">
      <h2 id="deck-title"></h2>
      <a href="#" id="back-btn">Back</a>
    </div>

    <div class="card-wrap">
      <div class="card" id="card" tabindex="0" role="button" aria-label="Flip card">
        <div class="face front"><p id="question"></p></div>
        <div class="face back"><p id="answer"></p></div>
      </div>
    </div>

    <div class="actions is-hidden" id="deck-actions">
      <button type="button" id="wrong-btn" class="btn-wrong">Wrong</button>
      <button type="button" id="right-btn" class="btn-right">Right</button>
    </div>
  </section>

  <!-- Score page -->
  <section id="view-score" class="view score" aria-label="Score">
    <p id="score-line"></p>
    <p id="score-sub"></p>
    <div class="actions">
      <button type="button" id="retry-btn">Retry</button>
      <button type="button" id="next-btn" class="primary">Next</button>
    </div>
  </section>

</main>

<script>
  const KEY = "flashcards.decks";
  const MAX_DECKS = 20;
  const MAX_PDF = 5 * 1024 * 1024;

  const $ = (id) => document.getElementById(id);

  let mode = "topic";
  let deck = null;   // { title, cards, index, flipped, attempts: [[true, false], ...] }
  let saved = loadDecks();

  // ---------- storage ----------
  function loadDecks() {
    try { return JSON.parse(localStorage.getItem(KEY)) || []; }
    catch { return []; }
  }
  function persist() {
    try { localStorage.setItem(KEY, JSON.stringify(saved.slice(0, MAX_DECKS))); }
    catch { setStatus("Could not save to this browser. Storage may be full.", true); }
  }

  // ---------- views ----------
  function show(name) {
    document.querySelectorAll(".view").forEach((v) =>
      v.classList.toggle("active", v.id === "view-" + name));
    window.scrollTo(0, 0);
  }
  function setStatus(message, isError = false) {
    const el = $("gen-status");
    el.textContent = message;
    el.classList.toggle("error", isError);
  }

  // ---------- generate page ----------
  document.querySelectorAll(".modes button").forEach((btn) => {
    btn.addEventListener("click", () => {
      mode = btn.dataset.mode;
      document.querySelectorAll(".modes button").forEach((b) =>
        b.setAttribute("aria-selected", String(b === btn)));
      document.querySelectorAll(".input-pane").forEach((p) =>
        p.hidden = p.dataset.mode !== mode);
      setStatus("");
    });
  });

  async function generate() {
    setStatus("");
    const form = new FormData();
    form.append("mode", mode);
    let title;

    if (mode === "pdf") {
      const file = $("pdf-file").files[0];
      if (!file) return setStatus("Choose a PDF first.", true);
      if (file.size > MAX_PDF) return setStatus("That PDF is larger than 5 MB.", true);
      form.append("pdf", file);
      title = file.name.replace(/\.pdf$/i, "");
    } else {
      const text = $(mode === "topic" ? "topic-text" : "questions-text").value.trim();
      if (!text) return setStatus(mode === "topic" ? "Type a topic first." : "Add at least one question.", true);
      form.append("text", text);
      title = text.split("\n")[0].slice(0, 60);
    }

    $("generate-btn").disabled = true;
    setStatus("Making your cards...");
    try {
      const res = await fetch("/generate", { method: "POST", body: form });
      const data = await res.json();
      if (!res.ok) return setStatus(data.error, true);
      setStatus("");
      startDeck(title, data);
    } catch {
      setStatus("Could not reach the server. Is it running?", true);
    } finally {
      $("generate-btn").disabled = false;
    }
  }

  function renderDecks() {
    const list = $("deck-list");
    list.replaceChildren();
    if (!saved.length) {
      const empty = document.createElement("li");
      empty.textContent = "No saved decks yet. Finished decks appear here.";
      empty.style.color = "var(--pencil)";
      list.append(empty);
      return;
    }
    saved.forEach((item, i) => {
      const li = document.createElement("li");

      const open = document.createElement("button");
      open.type = "button";
      open.className = "open";
      const name = document.createElement("strong");
      name.textContent = item.title;
      const meta = document.createElement("span");
      meta.className = "meta";
      meta.textContent = `${item.right} of ${item.total} right · ${new Date(item.date).toLocaleDateString()}`;
      open.append(name, meta);
      open.addEventListener("click", () => startDeck(item.title, item.cards));

      const del = document.createElement("button");
      del.type = "button";
      del.className = "delete";
      del.textContent = "Delete";
      del.addEventListener("click", () => {
        if (!confirm(`Delete "${item.title}"?`)) return;
        saved.splice(i, 1);
        persist();
        renderDecks();
      });

      li.append(open, del);
      list.append(li);
    });
  }

  // ---------- deck page ----------
  function startDeck(title, cards) {
    deck = { title, cards, index: 0, flipped: false, attempts: cards.map(() => []) };
    $("deck-title").textContent = title;
    renderCard();
    show("deck");
  }

  function renderCard() {
    const card = deck.cards[deck.index];
    $("question").textContent = card.question;
    $("answer").textContent = card.answer;
    $("card").classList.toggle("flipped", deck.flipped);
    $("deck-actions").classList.toggle("is-hidden", !deck.flipped);
  }

  function flip() {
    if (!deck || deck.flipped) return;
    deck.flipped = true;
    renderCard();
  }

  function mark(right) {
    if (!deck || !deck.flipped) return;
    deck.attempts[deck.index].push(right);
    renderScore();
    show("score");
  }

  // Score uses each card's latest attempt, so a retry replaces the earlier result.
  function tally() {
    let right = 0;
    let answered = 0;
    deck.attempts.forEach((a) => {
      if (a.length) {
        answered++;
        if (a[a.length - 1]) right++;
      }
    });
    return { right, answered };
  }

  function renderScore() {
    const { right, answered } = tally();
    const last = deck.index === deck.cards.length - 1;
    $("score-line").textContent = `${right} of ${answered} right`;
    $("score-sub").textContent = `Card ${deck.index + 1} of ${deck.cards.length}`;
    $("next-btn").textContent = last ? "Finish" : "Next";
  }

  function retry() {
    deck.flipped = false;
    renderCard();
    show("deck");
  }

  function next() {
    if (!deck) return;
    if (deck.index < deck.cards.length - 1) {
      deck.index++;
      deck.flipped = false;
      renderCard();
      show("deck");
    } else {
      finish();
    }
  }

  function finish() {
    const { right } = tally();
    saved.unshift({
      title: deck.title,
      date: new Date().toISOString(),
      right,
      total: deck.cards.length,
      cards: deck.cards,
    });
    persist();
    deck = null;
    renderDecks();
    show("generate");
    setStatus(`Saved to saved decks: ${right} of ${saved[0].total} right.`);
  }

  function goBack(event) {
    event.preventDefault();
    if (deck && tally().answered > 0 && !confirm("Leave this deck? Progress won't be saved.")) return;
    deck = null;
    show("generate");
  }

  // ---------- wiring ----------
  $("generate-btn").addEventListener("click", generate);
  $("card").addEventListener("click", flip);
  $("right-btn").addEventListener("click", () => mark(true));
  $("wrong-btn").addEventListener("click", () => mark(false));
  $("retry-btn").addEventListener("click", retry);
  $("next-btn").addEventListener("click", next);
  $("back-btn").addEventListener("click", goBack);

  document.addEventListener("keydown", (e) => {
    if (!deck || e.target.matches("textarea, input")) return;
    const onDeck = $("view-deck").classList.contains("active");
    const onScore = $("view-score").classList.contains("active");

    if (onDeck && e.key === " " && e.target.tagName !== "BUTTON") {
      e.preventDefault();
      flip();
    } else if (onDeck && deck.flipped && (e.key === "r" || e.key === "R")) {
      mark(true);
    } else if (onDeck && deck.flipped && (e.key === "w" || e.key === "W")) {
      mark(false);
    } else if (onScore && (e.key === "n" || e.key === "N")) {
      next();
    }
  });

  renderDecks();
  show("generate");
</script>
</body>
</html>
```

Your folder should now look like this:

```text
flashcard-app/
  app.py
  requirements.txt
  templates/
    index.html
  venv/
```

## Step 6: Run it

With `(venv)` showing and your key set:

```bash
python app.py
```

Open <http://127.0.0.1:5000> in your browser. Stop the app with Ctrl+C.

## Try it, then read it

Check that each of these works:

- **Topic:** type "how a CPU pipeline works" and generate cards
- **Questions:** type two questions, one per line
- **PDF:** upload lecture notes under 5 MB with selectable text
- Flip a card, mark it, and finish the deck
- Refresh the page and reopen the saved deck

Keyboard shortcuts: **Space** flips, **R** is right, **W** is wrong, **N** is next.

### Follow one request

| Where | What to find | What it does |
| --- | --- | --- |
| `index.html` | `generate()` | Sends your input to `/generate` |
| `app.py` | `generate()` | Reads the text or PDF |
| `app.py` | `build_prompt()` | Writes the instructions for the model |
| `app.py` | `json.loads(...)` and `valid` | Checks the model's reply |
| `index.html` | `startDeck()` | Shows the cards |
| `index.html` | `persist()` | Saves decks in your browser |

To test your understanding, copy `app.py` somewhere safe, empty the original, and rebuild it: home page first, topic cards, reply checking and PDF.

## Put it online

Deploying puts your app on a server so others can open it. You need free accounts on [github.com](https://github.com) and [render.com](https://render.com), and Git installed.

1. On GitHub, create a new empty repository named `flashcard-app`.
2. In your project terminal, run these lines. Replace `YOUR-USERNAME` with your GitHub username. They add only your three project items, so `venv` and your key stay on your computer.

   ```bash
   git init
   git add app.py requirements.txt templates
   git commit -m "Flashcard app"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/flashcard-app.git
   git push -u origin main
   ```

3. On Render, choose **New**, then **Web Service**, and connect the repository.
4. Build command: `pip install -r requirements.txt`
5. Start command: `gunicorn app:app`
6. Choose the free instance, add the environment variable `API_KEY` with your key, and deploy.

The free app sleeps after 15 idle minutes and takes about a minute to wake ([Render](https://render.com/docs/free)). Anyone with your link uses your Groq allowance.

## Common problems

| Problem | Fix |
| --- | --- |
| "API_KEY is not set" | Set the key in the same terminal (Step 2), then run the app again |
| "Groq returned status 401" | Your key is wrong; copy it again |
| "Groq returned status 429" | You hit the free limit; wait a minute |
| Groq error that mentions the model | The default model may have changed. Pick one at `console.groq.com/docs/models` and set `MODEL` the same way as `API_KEY` |
| "Could not reach Groq" | Check your internet |
| "Could not read the cards" | Generate again |
| "No text found in this PDF" | Use a PDF with selectable text, not a scan |
| `ModuleNotFoundError` | Activate `venv`, then install the requirements again |
| PowerShell blocks `activate` | Run `Set-ExecutionPolicy -Scope Process RemoteSigned`, then activate |
| Mac says port 5000 is in use | Run `python -m flask run --port 5001` and open <http://127.0.0.1:5001> |

## Challenges, easiest first

1. Change the colours at the top of `index.html`.
2. Change `build_prompt()` to make harder questions.
3. Let the user choose how many cards to make.
4. Add a button to review only the cards you got wrong.
