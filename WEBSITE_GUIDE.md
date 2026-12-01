# Building a React Website for the Indian Day Trader Tools

> **A finished version is built** in the sibling folder `../trader-web` (next to this project, not inside it).
> It follows this guide, with extras: a dark trading theme, a one-click "plan the trade" button, an alarm auto-check,
> a run log, and a price ladder. See `../trader-web/README.md` to run it. Because it lives outside this project,
> Part 8 (the `tests/test_repo.py` change) is not needed. It uses Vite 6, which works on your Node 20.16,
> so the Node update in Part 2 is optional.

This guide explains, step by step, how to build a website that:

1. Has a **Dashboard**: market open/closed, today's progress, a quick summary
2. Has a **Run Steps** screen: one **button for every command**, with the terminal output shown on the page
3. Has a **Results** screen: watchlist, plan, odds, orders, risk verdicts and alarms shown as tables and cards

You do **not** need to change any of the existing trading tools. The website sits on top of them.

---

## Part 1: The big picture (read this first)

### How it works, in one picture

```
┌──────────────────────┐     click      ┌───────────────────────┐    runs     ┌──────────────────────────┐
│  React website       │ ─────────────> │  Small Python server  │ ──────────> │  Your tools              │
│  (in your browser)   │                │  (the "bridge")       │             │  trader-entry/entry.py   │
│  localhost:5173      │ <───────────── │  127.0.0.1:8000       │ <────────── │  trader-exit/exit.py ... │
└──────────────────────┘   shows text   └───────────────────────┘   output    └──────────────────────────┘
                                                   │
                                                   └── also reads the saved files in trader/*.json
```

### A simple way to think about it (a restaurant)

| Restaurant | This project |
|---|---|
| **Menu and table** (what the customer sees) | **React website**: buttons, screens, tables |
| **Waiter** (takes the order to the kitchen) | **Python server**: gets a button click, runs the right command |
| **Kitchen** (does the real cooking) | **Your tools** (`entry.py`, `exit.py`, ...), which already work |
| **Plates on the counter** | **`trader/*.json` files**: the results each tool saves |

### Why do we need the "waiter" (Python server)?

A website runs inside the browser, and **a browser is not allowed to run programs on your computer** (for safety). So we need a small Python program that:
- listens for button clicks from the website,
- runs the matching tool (for example `python trader-exit/exit.py plan --write`),
- sends the output back to the website,
- and lets the website read the saved `trader/*.json` files.

### Good news: the tools are already website-friendly

| Fact | Why it helps |
|---|---|
| Almost every tool has a `--json` option | The server can hand clean data to the website |
| Every step saves a `trader/*.json` file | The Results screen just reads those files |
| Nothing ever places a real order | The website can't buy anything by accident |

---

## Part 2: What you need to install

### Step 2.1: Python (already done ✅)
You have Python 3.15. The server in this guide uses **only built-in Python**, so there is nothing to `pip install`. That matches the rest of the project.

### Step 2.2: Node.js (needs an update ⚠️)
React needs Node.js. You have **Node 20.16**, but the newest React starter tool (Vite) needs **Node 20.19 or newer**.

1. Go to **https://nodejs.org**
2. Download the version marked **LTS** (Long Term Support)
3. Install it (keep the default options)
4. Open a **new** terminal and check:
   ```
   node --version
   npm --version
   ```

### Step 2.3: A code editor
**VS Code** (https://code.visualstudio.com) is recommended.

---

## Part 3: The folders you will create

Everything new goes into one new folder called `web`, so your trading tools stay untouched:

```
indian-day-trader-skill/
├── trader-entry/ trader-exit/ ...      ← your existing tools (NO changes)
├── trader/                             ← the files the tools save (already exists)
└── web/                                ← NEW
    ├── backend/                        ← the Python "waiter"
    │   ├── commands.py                 ← the list of buttons and the command each one runs
    │   └── server.py                   ← the server itself
    └── frontend/                       ← the React website (created by a tool in Part 5)
        ├── vite.config.js
        └── src/
            ├── main.jsx                ← starts the app
            ├── App.jsx                 ← the top menu + the three screens
            ├── App.css                 ← the look (colours, spacing)
            ├── api.js                  ← how the website talks to the server
            ├── format.js               ← helpers: ₹ amounts and percentages
            ├── useFiles.js             ← loads the trader/*.json files
            ├── components/
            │   ├── StepCard.jsx        ← one button card (title, explanation, Run button)
            │   └── Terminal.jsx        ← the black box showing the output
            └── pages/
                ├── Dashboard.jsx       ← screen 1
                ├── Steps.jsx           ← screen 2 (the buttons)
                └── Results.jsx         ← screen 3 (tables and cards)
```

---

## Part 4: Build the Python server (the backend)

### Step 4.1: Create the folder
In PowerShell, from the project folder:
```
mkdir web\backend
```

### Step 4.2: Create `web/backend/commands.py`

This file is the **list of buttons**. Each entry says which tool to run, a simple explanation, what the user must type (if anything), and which files must exist first.

**Important safety idea:** the website can only run commands from this list. It can never run anything else.

```python
"""Every button on the website, and the exact command it runs.
Only commands in this list can ever run: the website cannot run anything else."""

import re

SYMBOL = re.compile(r"^[A-Z0-9&-]{1,20}(\.NS|\.BO)?$")   # RELIANCE, RELIANCE.NS, M&M.NS ...

# Things the user can type or choose on a button card
INPUTS = {
    "symbol": {"label": "Stock symbol", "placeholder": "RELIANCE.NS"},
    "stop": {"label": "Stop rule", "choices": ["or-mid", "or-low"], "default": "or-mid"},
    "target": {"label": "Target", "choices": ["1R", "1.5R", "2R"], "default": "2R"},
}

# group   = which section of the screen it appears in
# needs   = file keys (see FILES in server.py) that must exist first
# creates = the file this step saves
STEPS = [
    {"id": "status", "group": "1. Before the market", "title": "Is NSE open?",
     "explain": "Shows if the NSE is open right now, in India time.",
     "script": "trader-alerts/alerts.py", "args": ["status"], "inputs": [], "needs": [], "creates": None},
    {"id": "universe", "group": "1. Before the market", "title": "Build the stock list (monthly)",
     "explain": "Downloads the Nifty 500 list from NSE. Only needed once a month.",
     "script": "trader-scanner/scan.py", "args": ["universe", "--list", "nifty500"],
     "inputs": [], "needs": [], "creates": "trader/universe.txt"},
    {"id": "scan", "group": "1. Before the market", "title": "Scan for setups",
     "explain": "Checks yesterday's charts of every stock and makes a shortlist to watch. Takes a few minutes.",
     "script": "trader-scanner/scan.py", "args": ["daily"],
     "inputs": [], "needs": ["universe"], "creates": "trader/watchlist.json"},
    {"id": "news", "group": "1. Before the market", "title": "Check the news",
     "explain": "Headlines and NSE announcements from the last 12 hours for one stock.",
     "script": "trader-news/news.py", "args": ["--tickers", "{symbol}", "--hours", "12"],
     "inputs": ["symbol"], "needs": [], "creates": None},

    {"id": "entry_all", "group": "2. Find the entry", "title": "Check the whole watchlist",
     "explain": "Checks every watchlist stock: WAITING, TRIGGERED or EXPIRED.",
     "script": "trader-entry/entry.py", "args": ["watchlist"],
     "inputs": [], "needs": ["watchlist"], "creates": None},
    {"id": "entry", "group": "2. Find the entry", "title": "Check one stock and save it",
     "explain": "Checks one stock for a breakout above its 9:15 to 9:30 high and saves the result.",
     "script": "trader-entry/entry.py", "args": ["check", "{symbol}", "--setup", "orb", "--write"],
     "inputs": ["symbol"], "needs": [], "creates": "trader/entry.json"},

    {"id": "exit", "group": "3. Plan the trade", "title": "Plan the exit",
     "explain": "Sets the stop (cut the loss) and the target (take the profit) before you buy.",
     "script": "trader-exit/exit.py", "args": ["plan", "--stop", "{stop}", "--target", "{target}", "--write"],
     "inputs": ["stop", "target"], "needs": ["entry"], "creates": "trader/plan.json"},
    {"id": "timemachine", "group": "3. Plan the trade", "title": "Time machine (the odds)",
     "explain": "Replays the rest of the day 10,000 times and checks past days: is this trade worth it?",
     "script": "trader-timemachine/timemachine.py", "args": ["run", "--write"],
     "inputs": [], "needs": ["plan"], "creates": "trader/timemachine.json"},
    {"id": "budget", "group": "3. Plan the trade", "title": "How many shares",
     "explain": "Picks the number of shares so a loss at the stop stays inside your limit.",
     "script": "trader-budget/size.py", "args": ["--write"],
     "inputs": [], "needs": ["plan", "config"], "creates": "trader/orders.json"},
    {"id": "risk", "group": "3. Plan the trade", "title": "Safety check",
     "explain": "Checks the order against all your rules. PASS = allowed, BLOCK = do not trade.",
     "script": "trader-risk/check.py", "args": [],
     "inputs": [], "needs": ["orders"], "creates": "trader/state/risk.json"},
    {"id": "ticket", "group": "3. Plan the trade", "title": "Show the order slip",
     "explain": "Shows the exact order to type into Zerodha. Nothing is placed: you decide.",
     "script": "trader-broker/ticket.py", "args": ["show"],
     "inputs": [], "needs": ["orders"], "creates": None},

    {"id": "alerts_add", "group": "4. Watch the trade", "title": "Set the alarms",
     "explain": "Sets three alarms from your plan: stop, target and the 15:10 exit time.",
     "script": "trader-alerts/alerts.py", "args": ["add", "--from-plan"],
     "inputs": [], "needs": ["plan"], "creates": "trader/alerts.json"},
    {"id": "alerts_check", "group": "4. Watch the trade", "title": "Check the alarms",
     "explain": "Has the price hit the stop or the target, or is it time to exit?",
     "script": "trader-alerts/alerts.py", "args": ["check"],
     "inputs": [], "needs": ["alerts"], "creates": None},

    {"id": "analyst", "group": "5. Extra research", "title": "Company results",
     "explain": "Quarterly sales, profit and growth for one company.",
     "script": "trader-analyst/facts.py", "args": ["{symbol}"],
     "inputs": ["symbol"], "needs": [], "creates": None},
    {"id": "insider", "group": "5. Extra research", "title": "Big deals today",
     "explain": "Today's NSE bulk and block deals: big investors buying or selling.",
     "script": "trader-insider/insider.py", "args": ["deals"],
     "inputs": [], "needs": [], "creates": None},
]

STEP_BY_ID = {s["id"]: s for s in STEPS}


def clean(name, value):
    """Check what the user typed. Anything odd is refused, never passed on."""
    rule = INPUTS[name]
    v = str(value or "").strip() or rule.get("default", "")
    if name == "symbol":
        v = v.upper()
        if not SYMBOL.match(v):
            raise ValueError("The stock symbol looks wrong. Use something like RELIANCE or RELIANCE.NS")
        return v
    if v not in rule["choices"]:
        raise ValueError("%s must be one of: %s" % (rule["label"], ", ".join(rule["choices"])))
    return v


def build_command(step_id, params):
    """The tool and its arguments, as a list (never one string, so nothing can be sneaked in)."""
    step = STEP_BY_ID[step_id]
    values = {name: clean(name, params.get(name)) for name in step["inputs"]}
    return [step["script"]] + [a.format(**values) for a in step["args"]]


def public_steps():
    """What the website is told about each button."""
    out = []
    for s in STEPS:
        out.append({
            "id": s["id"], "group": s["group"], "title": s["title"], "explain": s["explain"],
            "needs": s["needs"], "creates": s["creates"],
            "inputs": [dict(INPUTS[n], name=n) for n in s["inputs"]],
            "command": "python " + " ".join([s["script"]] + s["args"]),
        })
    return out
```

**What's not on the list, on purpose:**
- `entry.py watch` runs forever. A button would never finish, so use "Check one stock" again instead.
- `ticket.py approve` records your "yes" to an order. Leave it out until everything else works, then add it with an "Are you sure?" pop-up.

### Step 4.3: Create `web/backend/server.py`

This is the "waiter". It answers four kinds of requests:

| Address | What it does |
|---|---|
| `GET /api/steps` | Sends the list of buttons |
| `GET /api/files` | Sends the contents of the `trader/*.json` files |
| `GET /api/status` | Is NSE open? (for the Dashboard) |
| `POST /api/run/<step id>` | Runs one step and sends back the terminal output |

```python
"""The bridge between the website and the trading tools.
Run it from the project folder:   python web/backend/server.py
It only listens on this computer (127.0.0.1), never on the network."""

import json
import re
import subprocess
import sys
import threading
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path

from commands import STEP_BY_ID, build_command, public_steps

ROOT = Path(__file__).resolve().parents[2]   # the project folder
TRADER = ROOT / "trader"
HOST, PORT = "127.0.0.1", 8000
TIMEOUT = 600                                # 10 minutes: the daily scan can be slow
RUN_LOCK = threading.Lock()                  # one tool at a time, so two never write the same file

# The saved files the website can read. Key -> path inside trader/
FILES = {
    "config": "config.json", "universe": "universe.txt", "watchlist": "watchlist.json",
    "entry": "entry.json", "plan": "plan.json", "timemachine": "timemachine.json",
    "orders": "orders.json", "risk": "state/risk.json", "alerts": "alerts.json", "prices": "prices.json",
}


def run_tool(command):
    """Run one tool exactly like the terminal would, and capture what it prints."""
    start = time.time()
    proc = subprocess.run(
        [sys.executable] + command, cwd=ROOT, capture_output=True, text=True,
        encoding="utf-8", errors="replace", timeout=TIMEOUT,
        env={**__import__("os").environ, "PYTHONIOENCODING": "utf-8"},
    )
    return {"command": "python " + " ".join(command), "exit_code": proc.returncode,
            "stdout": proc.stdout, "stderr": proc.stderr, "seconds": round(time.time() - start, 1)}


def read_files():
    out = {}
    for key, name in FILES.items():
        path = TRADER / name
        info = {"file": "trader/" + name, "exists": path.exists(), "updated": None, "data": None}
        if info["exists"]:
            info["updated"] = time.strftime("%Y-%m-%d %H:%M", time.localtime(path.stat().st_mtime))
            if name.endswith(".json"):
                try:
                    info["data"] = json.loads(path.read_text(encoding="utf-8"))
                except ValueError:
                    info["error"] = "not valid JSON"
        out[key] = info
    return out


class Handler(BaseHTTPRequestHandler):
    def send_json(self, code, data):
        body = json.dumps(data, ensure_ascii=False).encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        if self.path == "/api/steps":
            return self.send_json(200, public_steps())
        if self.path == "/api/files":
            return self.send_json(200, read_files())
        if self.path == "/api/status":
            result = run_tool(["trader-alerts/alerts.py", "status", "--json"])
            try:
                return self.send_json(200, json.loads(result["stdout"]))
            except ValueError:
                return self.send_json(500, {"error": result["stderr"] or "could not read the market status"})
        self.send_json(404, {"error": "not found"})

    def do_POST(self):
        match = re.fullmatch(r"/api/run/([a-z_]+)", self.path)
        if not match or match.group(1) not in STEP_BY_ID:
            return self.send_json(404, {"error": "unknown step"})
        try:
            length = int(self.headers.get("Content-Length") or 0)
            params = json.loads(self.rfile.read(length) or b"{}")
            command = build_command(match.group(1), params)
        except ValueError as e:
            return self.send_json(400, {"error": str(e)})
        if not RUN_LOCK.acquire(blocking=False):
            return self.send_json(409, {"error": "Another step is still running. Wait for it to finish."})
        try:
            return self.send_json(200, run_tool(command))
        except subprocess.TimeoutExpired:
            return self.send_json(504, {"error": "The step took longer than %d seconds and was stopped." % TIMEOUT})
        finally:
            RUN_LOCK.release()


if __name__ == "__main__":
    print("Trader API running on http://%s:%d  (press Ctrl+C to stop)" % (HOST, PORT))
    ThreadingHTTPServer((HOST, PORT), Handler).serve_forever()
```

### Step 4.4: Start the server and test it

```
python web/backend/server.py
```
You should see: `Trader API running on http://127.0.0.1:8000`

**Keep this terminal open.** Now open these addresses in your browser:

| Open this | You should see |
|---|---|
| http://127.0.0.1:8000/api/steps | The list of buttons, as JSON |
| http://127.0.0.1:8000/api/status | `"open": true` or `false` |
| http://127.0.0.1:8000/api/files | Your saved files (plan, orders, ...) |

✅ **Checkpoint:** if all three work, the backend is done.

---

## Part 5: Build the React website (the frontend)

Open a **second** terminal and leave the server running in the first one.

### Step 5.1: Create the React app
From the project folder:
```
cd web
npm create vite@latest frontend -- --template react
cd frontend
npm install
npm install react-router-dom
```
- **Vite** is the tool that creates and runs the React project.
- **react-router-dom** lets the website have several screens (Dashboard / Steps / Results).

### Step 5.2: Connect the website to the server: `web/frontend/vite.config.js`

Replace the whole file with the version below. The `proxy` line means: "when the website asks for `/api/...`, pass it on to the Python server".

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    proxy: { '/api': 'http://127.0.0.1:8000' },
  },
})
```

### Step 5.3: Delete the demo files
Vite creates a demo page. Delete these from `web/frontend/src/`: `App.css`, `index.css`, and the `assets` folder. You'll create your own `App.css` next.

### Step 5.4: `src/main.jsx`, which starts the app
```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
)
```

### Step 5.5: `src/api.js`: how the website talks to the server
```js
async function call(url, options) {
  const res = await fetch(url, options)
  const data = await res.json().catch(() => ({}))
  if (!res.ok) throw new Error(data.error || `Server error ${res.status}`)
  return data
}

export const getSteps = () => call('/api/steps')
export const getFiles = () => call('/api/files')
export const getStatus = () => call('/api/status')
export const runStep = (id, params) =>
  call(`/api/run/${id}`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(params),
  })
```

### Step 5.6: `src/format.js`: show ₹ and % nicely
```js
export const rupee = (x) =>
  x == null ? '–' : '₹' + Number(x).toLocaleString('en-IN', { minimumFractionDigits: 2, maximumFractionDigits: 2 })

export const pct = (x) => (x == null ? '–' : (x * 100).toFixed(1) + '%')

export const today = () => new Date().toLocaleDateString('en-CA')   // YYYY-MM-DD
```

### Step 5.7: `src/useFiles.js`: load the saved files (used by every screen)
```js
import { useCallback, useEffect, useState } from 'react'
import { getFiles } from './api.js'

export function useFiles() {
  const [files, setFiles] = useState(null)
  const [error, setError] = useState(null)

  const refresh = useCallback(() => {
    getFiles()
      .then((f) => { setFiles(f); setError(null) })
      .catch((e) => setError(e.message))
  }, [])

  useEffect(() => { refresh() }, [refresh])
  return { files, error, refresh }
}
```

### Step 5.8: `src/App.jsx`: the top menu and the three screens
```jsx
import { NavLink, Route, Routes } from 'react-router-dom'
import Dashboard from './pages/Dashboard.jsx'
import Steps from './pages/Steps.jsx'
import Results from './pages/Results.jsx'
import './App.css'

export default function App() {
  return (
    <div className="app">
      <header className="topbar">
        <h1>Indian Day Trader</h1>
        <nav>
          <NavLink to="/" end>Dashboard</NavLink>
          <NavLink to="/steps">Run steps</NavLink>
          <NavLink to="/results">Results</NavLink>
        </nav>
        <span className="badge">Practice mode · nothing is ever bought automatically</span>
      </header>
      <main>
        <Routes>
          <Route path="/" element={<Dashboard />} />
          <Route path="/steps" element={<Steps />} />
          <Route path="/results" element={<Results />} />
        </Routes>
      </main>
    </div>
  )
}
```

### Step 5.9: `src/components/Terminal.jsx`: the black output box
```jsx
export default function Terminal({ output, running }) {
  if (running) return <pre className="terminal">Running… please wait (a scan can take a few minutes)</pre>
  if (!output) return <pre className="terminal">Click a Run button. The output appears here, just like in the terminal.</pre>
  if (output.error) return <pre className="terminal error">{output.error}</pre>
  return (
    <div>
      <p className="muted">
        {output.command} · {output.seconds}s · exit code {output.exit_code}
      </p>
      <pre className="terminal">{output.stdout || '(no output)'}</pre>
      {output.stderr && <pre className="terminal error">{output.stderr}</pre>}
    </div>
  )
}
```

**About the "exit code":** `0` usually means "done". A different number is **not always an error**. For example, `alerts.py check` gives `1` when no alarm rang, and the risk check gives a non-zero code when it says BLOCK. Always read the text.

### Step 5.10: `src/components/StepCard.jsx`: one button card
Each card shows the title, a simple explanation, any input boxes, the real command, and the **Run** button.
If a needed file is missing, the button is **disabled** and tells you what to do first. That prevents mistakes like running "Plan the exit" before "Check one stock".

```jsx
import { useState } from 'react'

export default function StepCard({ step, files, busy, running, onRun }) {
  const [params, setParams] = useState(() =>
    Object.fromEntries(step.inputs.map((i) => [i.name, i.default || ''])),
  )
  const missing = files ? step.needs.filter((key) => !files[key]?.exists) : []
  const set = (name, value) => setParams({ ...params, [name]: value })

  return (
    <div className="card step">
      <h3>{step.title}</h3>
      <p>{step.explain}</p>

      {step.inputs.map((i) => (
        <label key={i.name}>
          {i.label}
          {i.choices ? (
            <select value={params[i.name]} onChange={(e) => set(i.name, e.target.value)}>
              {i.choices.map((c) => <option key={c}>{c}</option>)}
            </select>
          ) : (
            <input value={params[i.name]} placeholder={i.placeholder} onChange={(e) => set(i.name, e.target.value)} />
          )}
        </label>
      ))}

      {missing.length > 0 && (
        <p className="warn">Do an earlier step first: {missing.map((m) => files[m].file).join(', ')} is missing.</p>
      )}

      <code className="cmd">{step.command}</code>
      <div className="row">
        <button disabled={busy || missing.length > 0} onClick={() => onRun(step, params)}>
          {running ? 'Running…' : 'Run'}
        </button>
        {step.creates && <small className="muted">Saves {step.creates}</small>}
      </div>
    </div>
  )
}
```

### Step 5.11: `src/pages/Steps.jsx`: screen 2, all the buttons
Buttons on the left, grouped in trading-day order. The output box is on the right.

```jsx
import { useEffect, useState } from 'react'
import { getSteps, runStep } from '../api.js'
import { useFiles } from '../useFiles.js'
import StepCard from '../components/StepCard.jsx'
import Terminal from '../components/Terminal.jsx'

export default function Steps() {
  const [steps, setSteps] = useState([])
  const [running, setRunning] = useState(null)
  const [output, setOutput] = useState(null)
  const { files, refresh } = useFiles()

  useEffect(() => {
    getSteps().then(setSteps).catch((e) => setOutput({ error: 'Is the Python server running? ' + e.message }))
  }, [])

  async function run(step, params) {
    setRunning(step.id)
    setOutput(null)
    try {
      setOutput(await runStep(step.id, params))
    } catch (e) {
      setOutput({ error: e.message })
    } finally {
      setRunning(null)
      refresh()                     // a step may have saved a new file: unlock the next buttons
    }
  }

  const groups = [...new Set(steps.map((s) => s.group))]
  return (
    <div className="two-col">
      <section>
        {groups.map((g) => (
          <div key={g}>
            <h2>{g}</h2>
            {steps.filter((s) => s.group === g).map((s) => (
              <StepCard key={s.id} step={s} files={files} busy={running !== null}
                        running={running === s.id} onRun={run} />
            ))}
          </div>
        ))}
      </section>
      <section className="sticky">
        <h2>Output</h2>
        <Terminal output={output} running={running} />
      </section>
    </div>
  )
}
```

### Step 5.12: `src/pages/Dashboard.jsx`: screen 1
Shows: market open/closed, **today's progress** (which steps are done today), and quick summary cards.

```jsx
import { useEffect, useState } from 'react'
import { Link } from 'react-router-dom'
import { getStatus } from '../api.js'
import { useFiles } from '../useFiles.js'
import { pct, rupee, today } from '../format.js'

const DAY_FLOW = [
  ['watchlist', 'Scan'], ['entry', 'Entry check'], ['plan', 'Exit plan'], ['timemachine', 'Time machine'],
  ['orders', 'Shares'], ['risk', 'Safety check'], ['alerts', 'Alarms'],
]

export default function Dashboard() {
  const [status, setStatus] = useState(null)
  const { files, error } = useFiles()

  useEffect(() => {
    const load = () => getStatus().then(setStatus).catch(() => setStatus(null))
    load()
    const timer = setInterval(load, 60000)            // refresh every minute
    return () => clearInterval(timer)
  }, [])

  if (error) return <p className="warn">Cannot reach the Python server. Start it with: python web/backend/server.py</p>
  if (!files) return <p>Loading…</p>

  const doneToday = (key) => files[key]?.exists && files[key].updated?.startsWith(today())
  const plan = files.plan.data
  const mc = files.timemachine.data?.mc
  const risk = files.risk.data?.results?.[0]
  const hits = files.watchlist.data?.hits ?? []

  return (
    <div>
      <div className="card">
        <h2>Market</h2>
        {status ? (
          <p className={status.open ? 'good' : 'bad'}>
            NSE is {status.open ? 'OPEN' : 'CLOSED'} · {status.now_ist} IST · {status.reason}
            {!status.open && ` · next open ${status.next_open}`}
          </p>
        ) : <p className="muted">Checking…</p>}
      </div>

      <div className="card">
        <h2>Today's progress</h2>
        <ol className="progress">
          {DAY_FLOW.map(([key, label]) => (
            <li key={key} className={doneToday(key) ? 'done' : ''}>
              {doneToday(key) ? '✅' : '⬜'} {label}
              {files[key]?.exists && !doneToday(key) && <small className="muted"> (old: {files[key].updated})</small>}
            </li>
          ))}
        </ol>
        <Link to="/steps">Go to the steps →</Link>
      </div>

      <div className="grid">
        <div className="card"><h3>Watchlist</h3><p className="big">{hits.length}</p><p>stocks to watch</p></div>
        <div className="card">
          <h3>Current plan</h3>
          {plan ? <p>{plan.symbol}<br />Buy {rupee(plan.entry)} · Stop {rupee(plan.stop)} · Target {rupee(plan.target)}</p>
                : <p className="muted">No plan yet</p>}
        </div>
        <div className="card">
          <h3>Odds</h3>
          {mc ? <p>Win {pct(mc.p_target)} · Loss {pct(mc.p_stop)}</p> : <p className="muted">Run the time machine</p>}
        </div>
        <div className="card">
          <h3>Safety check</h3>
          {risk ? <p className={risk.verdict === 'PASS' ? 'good big' : 'bad big'}>{risk.verdict}</p>
                : <p className="muted">Not checked yet</p>}
        </div>
      </div>
    </div>
  )
}
```

### Step 5.13: `src/pages/Results.jsx`: screen 3
Shows every saved file as an easy table or card. The **"Last updated"** time on each card shows whether a result is from today or an old day.

```jsx
import { useFiles } from '../useFiles.js'
import { pct, rupee } from '../format.js'

function Box({ title, file, children }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      {file?.exists ? (
        <>
          <p className="muted">Last updated {file.updated} · {file.file}</p>
          {children}
        </>
      ) : <p className="muted">Not created yet ({file?.file})</p>}
    </div>
  )
}

export default function Results() {
  const { files, error, refresh } = useFiles()
  if (error) return <p className="warn">Cannot reach the Python server: {error}</p>
  if (!files) return <p>Loading…</p>

  const w = files.watchlist.data, e = files.entry.data, p = files.plan.data
  const tm = files.timemachine.data, o = files.orders.data, r = files.risk.data, a = files.alerts.data

  return (
    <div>
      <button onClick={refresh}>Refresh</button>

      <Box title="1. Watchlist (from the scan)" file={files.watchlist}>
        <table>
          <thead><tr><th>Stock</th><th>Pattern</th><th>Price</th><th>RSI</th></tr></thead>
          <tbody>
            {(w?.hits ?? []).slice(0, 50).map((h) => (
              <tr key={h.symbol}><td>{h.symbol}</td><td>{h.setups?.join(', ')}</td><td>{rupee(h.price)}</td><td>{h.rsi}</td></tr>
            ))}
          </tbody>
        </table>
      </Box>

      <Box title="2. Entry check" file={files.entry}>
        {e && <p><b>{e.symbol}</b>: <span className={e.status === 'triggered' ? 'good' : ''}>{e.status?.toUpperCase()}</span>
          {e.price != null && <> at {rupee(e.price)} ({e.time})</>}
          {e.opening_range && <> · opening range {rupee(e.opening_range.low)} to {rupee(e.opening_range.high)}</>}</p>}
      </Box>

      <Box title="3. Exit plan" file={files.plan}>
        {p && <table><tbody>
          <tr><td>Stock</td><td>{p.symbol} ({p.date})</td></tr>
          <tr><td>Buy</td><td>{rupee(p.entry)}</td></tr>
          <tr><td>Stop (cut the loss)</td><td className="bad">{rupee(p.stop)}</td></tr>
          <tr><td>Target (take the profit)</td><td className="good">{rupee(p.target)}</td></tr>
          <tr><td>Risk per share</td><td>{rupee(p.risk_per_share)}</td></tr>
          <tr><td>Exit by</td><td>{p.flat_by} IST</td></tr>
        </tbody></table>}
      </Box>

      <Box title="4. Time machine (the odds)" file={files.timemachine}>
        {tm && <>
          <p>Win {pct(tm.mc?.p_target)} · Loss {pct(tm.mc?.p_stop)} · Neither {pct(tm.mc?.p_neither)}</p>
          <div className="bar">
            <span className="win" style={{ width: pct(tm.mc?.p_target) }} />
            <span className="loss" style={{ width: pct(tm.mc?.p_stop) }} />
          </div>
          {tm.history && <p>In the past: {tm.history.triggered} times · {tm.history.target} wins · {tm.history.stop} losses</p>}
          <p><b>Verdict:</b> {tm.verdict}</p>
        </>}
      </Box>

      <Box title="5. Orders (how many shares)" file={files.orders}>
        <table>
          <thead><tr><th>Stock</th><th>Side</th><th>Shares</th><th>Max loss</th><th>Why</th></tr></thead>
          <tbody>
            {(o?.orders ?? []).map((x, i) => (
              <tr key={i}><td>{x.symbol}</td><td>{x.side}</td><td>{x.qty}</td><td>{rupee(x.max_loss_inr)}</td><td>{x.why}</td></tr>
            ))}
          </tbody>
        </table>
      </Box>

      <Box title="6. Safety check" file={files.risk}>
        {(r?.results ?? []).map((x) => (
          <div key={x.index}>
            <p><b>{x.symbol}</b>: <span className={x.verdict === 'PASS' ? 'good' : 'bad'}>{x.verdict}</span></p>
            <ul>{[...(x.reasons ?? []), ...(x.info ?? [])].map((t, i) => <li key={i}>{t}</li>)}</ul>
          </div>
        ))}
      </Box>

      <Box title="7. Alarms" file={files.alerts}>
        <ul>
          {(a?.rules ?? []).map((x) => (
            <li key={x.id}>{x.symbol}: {x.type} {x.price != null ? rupee(x.price) : x.at}</li>
          ))}
        </ul>
      </Box>
    </div>
  )
}
```

### Step 5.14: `src/App.css`: the look
```css
* { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, sans-serif; background: #f4f6f8; color: #1d2329; }
.topbar { display: flex; align-items: center; gap: 24px; padding: 12px 24px; background: #12324f; color: white; flex-wrap: wrap; }
.topbar h1 { font-size: 20px; margin: 0; }
.topbar nav a { color: #cfe0f0; margin-right: 16px; text-decoration: none; }
.topbar nav a.active { color: white; font-weight: 700; border-bottom: 2px solid #ffb703; }
.badge { margin-left: auto; font-size: 12px; background: #ffb703; color: #12324f; padding: 4px 8px; border-radius: 4px; }
main { padding: 24px; max-width: 1300px; margin: 0 auto; }
.card { background: white; border-radius: 8px; padding: 16px 20px; margin-bottom: 16px; box-shadow: 0 1px 3px rgba(0,0,0,.08); }
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 16px; }
.two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
.sticky { position: sticky; top: 16px; align-self: start; }
.step label { display: block; margin: 8px 0; }
.step input, .step select { margin-left: 8px; padding: 4px 8px; }
.cmd { display: block; font-size: 12px; background: #eef2f5; padding: 6px 8px; border-radius: 4px; margin: 8px 0; }
.row { display: flex; align-items: center; gap: 12px; }
button { background: #12324f; color: white; border: none; padding: 8px 18px; border-radius: 6px; cursor: pointer; }
button:disabled { background: #9aa7b2; cursor: not-allowed; }
.terminal { background: #0d1117; color: #d1e7dd; padding: 16px; border-radius: 8px; white-space: pre-wrap; font-size: 13px; min-height: 200px; }
.terminal.error { color: #ffb4b4; min-height: 0; }
.muted { color: #6b7782; font-size: 13px; }
.warn { color: #9a6700; background: #fff8e1; padding: 6px 10px; border-radius: 4px; }
.good { color: #1a7f37; font-weight: 700; }
.bad { color: #c62828; font-weight: 700; }
.big { font-size: 28px; margin: 4px 0; }
.progress { list-style: none; padding: 0; display: flex; gap: 16px; flex-wrap: wrap; }
.progress li.done { font-weight: 700; }
table { border-collapse: collapse; width: 100%; }
td, th { text-align: left; padding: 6px 8px; border-bottom: 1px solid #e3e8ec; }
.bar { display: flex; height: 14px; background: #e3e8ec; border-radius: 7px; overflow: hidden; margin: 8px 0; }
.bar .win { background: #2e9e4f; }
.bar .loss { background: #d64545; }
@media (max-width: 900px) { .two-col { grid-template-columns: 1fr; } }
```

---

## Part 6: Run the whole thing

You need **two terminals open at the same time**:

| Terminal 1: the server | Terminal 2: the website |
|---|---|
| `cd` to the project folder | `cd web\frontend` |
| `python web/backend/server.py` | `npm run dev` |

Then open **http://localhost:5173** in your browser.

---

## Part 7: Test every screen (checklist)

Go through this list in order:

- [ ] **Dashboard:** shows NSE OPEN/CLOSED and the time
- [ ] **Dashboard:** today's progress shows ⬜ for steps not done today
- [ ] **Run steps → "Is NSE open?":** the output appears in the black box
- [ ] **"Check one stock" with an empty symbol:** shows a friendly error, not a crash
- [ ] **"Check one stock" with `RELIANCE.NS`:** WAITING / TRIGGERED / EXPIRED appears
- [ ] **"Plan the exit":** greyed out until `trader/entry.json` exists ✅
- [ ] **Click two buttons quickly:** the second says "Another step is still running"
- [ ] **"Scan for setups":** shows "Running…" for a few minutes, then the output
- [ ] **Results:** every card shows "Last updated" with today's date after you run the steps
- [ ] **Stop the Python server, then reload the website:** shows "Cannot reach the Python server"

---

## Part 8: Keep the project's own tests passing

The project has a test that checks the main folder contains only certain things. Adding `web/` (and the `.md` notes) makes that test fail. That's harmless, but you can tell the test about the new folder.

In `tests/test_repo.py`, find:
```python
self.assertEqual(root, sorted([".claude-plugin", "LICENSE", "README.md", "INDIA_MIGRATION_GUIDE.md",
                               "tests"] + SKILLS))
```
and add `"web"` (and your notes files) to the list. Then run:
```
python -m unittest discover -s tests
```

Also add these lines to a `.gitignore` file in the project folder, so the large `node_modules` folder is never committed:
```
web/frontend/node_modules/
web/frontend/dist/
```

---

## Part 9: Safety rules (please keep these)

1. **The server only listens on `127.0.0.1`** (your own computer). Never change it to `0.0.0.0`, and never put it on the internet. Anyone who could reach it could run your tools.
2. **Only commands in `commands.py` can run.** Never add a "run any command" box.
3. **Commands are passed as a list, never as one text string** (no `shell=True`). This stops anyone from sneaking extra commands in through the symbol box.
4. **No button places real orders.** The tools can't place orders anyway. If you ever add `ticket.py approve`, add an "Are you sure?" pop-up.
5. **Keep `paper: true`** in `trader/config.json` while learning.

---

## Part 10: Improvements to add later (in this order)

| # | Improvement | What you'll learn |
|---|---|---|
| 1 | **"Run the whole day" button** that runs exit → time machine → budget → risk → ticket in one click, stopping at the first problem | Calling several steps one after another |
| 2 | **Auto-refresh alarms**: run "Check the alarms" every 2 minutes while a trade is open | `setInterval` in React |
| 3 | **Live output**: show lines as they print, instead of all at the end | Streaming (Server-Sent Events) |
| 4 | **Price chart** of the stock with entry, stop and target lines | A chart library such as Recharts |
| 5 | **Journal page**: save each day's result (win/loss, ₹) and show a running total | Saving data, simple charts |
| 6 | **Many stocks at once**: per-stock files (`trader/day/SBIN.NS/plan.json` ...) | See the "automatic runner" idea |
| 7 | **One command to start**: `npm run build`, then let the Python server also serve the `dist` folder | Production builds |

---

## Part 11: When something goes wrong

| Problem | Cause | Fix |
|---|---|---|
| `npm create vite` fails or says Node is too old | Node 20.16 | Install the Node **LTS** from nodejs.org, then open a new terminal |
| Website says "Cannot reach the Python server" | The server isn't running | Start `python web/backend/server.py` in another terminal |
| `ModuleNotFoundError: No module named 'commands'` | Started from the wrong place, or the file name is misspelled | Check that the file is `web/backend/commands.py` |
| `Address already in use` | The server is already running in another window | Close the other one, or press Ctrl+C there |
| Output shows `fromisoformat` errors | The old Python 3.6 was used | Run `python --version`. It must say 3.15 |
| ₹ symbols look broken | Text encoding | The server already sets UTF-8. Make sure you copied the `PYTHONIOENCODING` line |
| A button stays "Running…" for a long time | The scan downloads data for ~500 stocks | Wait. It stops by itself after 10 minutes at most |
| Results show yesterday's numbers | Steps weren't run today | Check the "Last updated" date. Run the steps again |

---

## The order of work (summary)

```
1. Update Node.js (LTS)                       → Part 2
2. Create web/backend/commands.py             → Part 4.2
3. Create web/backend/server.py               → Part 4.3
4. Start the server and test the 3 addresses  → Part 4.4   ✅ checkpoint
5. Create the React app with Vite             → Part 5.1
6. Add the proxy, then the files 5.4 to 5.14  → Part 5
7. Start both and open localhost:5173         → Part 6
8. Go through the test checklist              → Part 7     ✅ checkpoint
9. Update tests/test_repo.py and .gitignore   → Part 8
10. Add improvements one at a time            → Part 10
```

*This website only shows what the tools do. It is practice software, not financial advice.*
