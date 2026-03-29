# 🤖 Rule-Based Web Research Assistant

A hands-on AI agent built in a Jupyter notebook that searches Wikipedia and the live web, summarizes results using a T5-small language model, and presents everything through an interactive ipywidgets UI — all running locally in VS Code.

> Built as a practical implementation of the **Perceive → Think → Act** agent loop, based on the book *"Hands-on: Building a Rule-Based Web Research Assistant"* with significant enhancements.

---

## 📸 Preview

```
┌─────────────────────────────────────────────┐
│  🤖 Web Research Assistant                   │
│  ─────────────────────────────────────────  │
│  Topic   [ Reinforcement learning         ]  │
│  Mode    [ Auto ] [ Wikipedia ] [ Web     ]  │
│          [ Research 🔍 ]  Ready...           │
│                                              │
│  Summary                                     │
│  ▌ Reinforcement learning is a machine       │
│    learning paradigm where an agent learns…  │
│                                              │
│  Sources                                     │
│  🔗 en.wikipedia.org/wiki/Reinforcement_…   │
│                                              │
│  Session History          [ Clear ]          │
│  ● auto  Reinforcement learning              │
│    2025-03-26 10:14  · wikipedia.org/…       │
│                                              │
│  Export  [ .txt ]  [ .csv ]                  │
└─────────────────────────────────────────────┘
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔍 Wikipedia search | Fetches full article content via the `wikipedia` library |
| 🌐 Live web search | DuckDuckGo search for recent news — no API key needed |
| 🔀 Auto-fallback | Tries Wikipedia first; switches to web if page not found |
| 🧠 T5 summarization | Summarizes retrieved text using the `t5-small` model |
| 🖥️ ipywidgets UI | Full interactive UI inside the Jupyter notebook |
| 📚 Session history | Tracks every topic researched in the current session |
| 💾 Export | Saves session to `.txt` and `.csv` in your project folder |
| 🏷️ Source citations | Every summary shows the source URLs it was built from |

---

## 🗂️ Project Structure

```
web-research-assistant/
│
├── research_assistant.ipynb   ← Single notebook — core logic + UI all in one
├── requirements.txt           ← All dependencies
├── README.md                  ← This file
│
├── research_session.txt       ← Auto-created on export (git-ignored)
└── research_session.csv       ← Auto-created on export (git-ignored)
```

> Everything lives in one notebook — the core logic (Cells 1–9) and the ipywidgets UI cells are all inside `research_assistant.ipynb`. No separate UI file needed.

---

## ⚙️ Installation

### Prerequisites
- Python 3.9+
- VS Code with the **Python** and **Jupyter** extensions

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/web-research-assistant.git
cd web-research-assistant
```

### 2. Create a virtual environment
```bash
# Windows
python -m venv research_env
research_env\Scripts\activate

# Mac / Linux
python -m venv research_env
source research_env/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Open in VS Code
```bash
code research_assistant.ipynb
```

Select `research_env` as the kernel (top-right kernel picker in VS Code), then run cells top to bottom with `Shift+Enter`.

---

## 🚀 Usage

### Running the notebook
Run **Cells 1–9** in order. The first run downloads the T5-small model (~500 MB) and caches it — subsequent runs are instant.

### Interactive UI
After running Cells 1–7 (model + agent must be loaded), run the UI cells at the bottom of the notebook to launch the full interactive interface.

### Source mode options

| Mode | How to use | When to use |
|---|---|---|
| **Auto** | Select in UI or just type topic | Default — tries Wikipedia, falls back to web |
| **Wikipedia** | Select in UI or prefix `wiki:` | Stable, encyclopedic topics |
| **Live Web** | Select in UI or prefix `web:` | Recent news, current events |

```
# Prefix examples in the topic input box:
web:AI chip shortage 2025
wiki:Alan Turing
```

### Exporting results
Click **Export .txt** or **Export .csv** in the UI, or run in a cell:
```python
agent.export_txt("my_research.txt")
agent.export_csv("my_research.csv")
```
Files are saved to your project folder and shown in the VS Code Explorer.

---

## 🧠 How It Works

The agent follows the **Perceive → Think → Act** loop — the fundamental rhythm of every AI agent:

```
User Input
    │
    ▼
┌─────────────────────────────────────────┐
│  PERCEIVE: Gather Raw Content           │
│  ┌────────────┐   ┌──────────────────┐  │
│  │ Wikipedia  │   │  DuckDuckGo Web  │  │
│  └────────────┘   └──────────────────┘  │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│  THINK: Trim content to 3000 chars      │
│         (T5 token limit preparation)    │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│  ACT: T5-small summarizes the content   │
└─────────────────────────────────────────┘
    │
    ▼
Summary + Sources → Memory → Session Log → Export
```

### Summarization pipeline
T5 follows a 3-step process:
1. **Tokenize** — converts text to numbers the model understands
2. **Generate** — beam search (4 beams) produces summary token IDs
3. **Decode** — converts token IDs back to readable text

---

## 📦 Dependencies

| Library | Version | Purpose |
|---|---|---|
| `wikipedia` | latest | Fetch Wikipedia article content |
| `transformers` | ≥4.30 | Load and run the T5-small model |
| `torch` | ≥2.0 | PyTorch deep learning engine for T5 |
| `sentencepiece` | latest | Tokenizer required by T5 |
| `duckduckgo-search` | latest | Live web search, no API key |
| `ipywidgets` | ≥8.0 | Interactive UI inside Jupyter |

---

## 📓 Notebook Cells

| Cell | Name | Description |
|---|---|---|
| 1 | Install | Installs all libraries via `%pip install` |
| 2 | Imports | Loads libraries and starts session timer |
| 3 | Load Model | Downloads and caches T5-small from Hugging Face |
| 4 | Tool 1 | `search_wikipedia()` — Wikipedia fetcher |
| 5 | Tool 2 | `search_web_live()` — DuckDuckGo live search |
| 6 | Tool 3 | `summarize_text()` — T5 summarization pipeline |
| 7 | Agent | `WebResearchAgent` class — orchestrates all tools |
| 8 | Loop | Interactive CLI research loop |
| 9 | Batch Test | Automated test of all three modes + export |
| 10+ | UI | ipywidgets UI cells — CSS injection, widget definitions, event handlers, layout assembly |

> The UI is written directly in the notebook as additional cells after Cell 9. Run Cells 1–7 first to set up the agent, then run the UI cells to launch the interface.

---

## 🔧 Enhancements Over the Book

The original book uses Wikipedia-only search and a simple CLI loop. This implementation adds:

- ✅ **DuckDuckGo live web search** — covers recent news Wikipedia doesn't have
- ✅ **Auto-fallback** — seamlessly switches sources on failure
- ✅ **Source URL citations** — every summary is traceable
- ✅ **Multi-topic session memory** — research N topics per run
- ✅ **Session export** — `.txt` and `.csv` saved locally
- ✅ **ipywidgets UI** — full interactive interface inside the notebook
- ✅ **Force-mode prefixes** — `web:` and `wiki:` in the topic input

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- Original concept from *"Hands-on: Building a Rule-Based Web Research Assistant"*
- [Hugging Face](https://huggingface.co/) for the T5-small model
- [DuckDuckGo](https://duckduckgo.com/) for the free search API
- [ipywidgets](https://ipywidgets.readthedocs.io/) for the notebook UI toolkit
