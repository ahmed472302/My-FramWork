# 🛡️ The Guider: CyberInvestigation

**A curated OSINT and cybersecurity tool directory with a friendly AI robot guide.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=nodedotjs&logoColor=white)

CyberInvestigation is an educational website that brings **38 third-party research tools** across **9 categories** into one place. You can search and filter the tools, keep private research notes, and ask **The Guider**, an animated robot assistant, what each tool does.

> ⚠️ This project is a directory. It does not run investigations, query the listed services or collect data about any target.

---

## 📑 Table of Contents

- [Features](#-features)
- [Tool Categories](#-tool-categories)
- [Tech Stack](#️-tech-stack)
- [Getting Started](#-getting-started)
- [AI Assistant Setup](#-ai-assistant-setup)
- [Project Structure](#-project-structure)
- [Customization](#-customization)
- [Privacy and Security](#-privacy-and-security)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [Disclaimer](#️-disclaimer)

## ✨ Features

### 🔎 Tool Directory
- Live search by name, keyword or capability
- Filters for category and investigation type
- Press `/` to jump to the search box
- One-click category cards with resource counts

### 🤖 The Guider Assistant
- A robot button that roams around the screen
- Click any tool card to hear what that tool is for
- Chat in **Roman Urdu**, with quick-question buttons
- Voice replies using the browser’s speech synthesis, with an on/off switch
- Runs on a **free local model (Ollama)** or the **Claude API**
- Falls back to built-in answers about the project when the AI is unavailable

### 📝 Research Workspace
- Save notes with a title and research area
- Delete entries you no longer need
- Notes are stored in your browser’s `localStorage`

### 🎨 Interface
- “Sunset Portal” hero design with a custom SVG landscape
- Responsive layout for desktop and mobile
- Skip link, ARIA labels and reduced-motion support for the roaming assistant

## 🗂 Tool Categories

| Category | Tools | Examples |
|---|:---:|---|
| Domain & Website Intelligence | 6 | who.is, Shodan, Searchcode |
| OSINT & Digital Research | 7 | Maltego, NAMINT, ZeeMaps |
| Malware & Threat Intelligence | 7 | VirusTotal, ID Ransomware |
| Digital Forensics & File Analysis | 4 | Autopsy, CyberChef |
| Email & Identity Research | 4 | Have I Been Pwned, Emailable |
| Image & AI Content Detection | 2 | Hive AI Detection, Decopy |
| Network & URL Analysis | 2 | WhereGoes, IPLogger |
| Maps & Geospatial Intelligence | 3 | IntoFuture Maps, FindByPlate |
| Additional Research Resources | 3 | Ollama, Research Spreadsheet |

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Backend | Node.js built-in `http` module (no npm packages) |
| AI | Ollama (`llama3.2` by default) or Claude API |
| Assets | Font Awesome, Google Fonts, inline SVG |

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) 18 or newer
- A modern web browser
- Optional, for AI chat: [Ollama](https://ollama.com/) or an Anthropic API key

### Installation

```bash
git clone https://github.com/YOUR-USERNAME/The-Guider.git
cd The-Guider
node server.js
```

Then open **http://localhost:3000** in your browser. No `npm install` is needed.

> 💡 You can also open `index.html` directly. The directory and notes work, and the assistant uses its built-in answers.

## 🧠 AI Assistant Setup

Choose one of the two options.

### Option A: Ollama (free, runs locally)

1. Install [Ollama](https://ollama.com/).
2. Download the model:
   ```bash
   ollama pull llama3.2
   ```
3. Start the website:
   ```bash
   node server.js
   ```

To use another model, set the `OLLAMA_MODEL` environment variable to its name.

### Option B: Claude API (paid)

Set your API key in the same terminal before starting the server.

**macOS / Linux**
```bash
export ANTHROPIC_API_KEY="your-api-key"
node server.js
```

**Windows PowerShell**
```powershell
$env:ANTHROPIC_API_KEY="your-api-key"
node server.js
```

**Windows Command Prompt**
```cmd
set ANTHROPIC_API_KEY=your-api-key
node server.js
```

The terminal shows which provider is active: `(AI: Claude)` or `(AI: Ollama)`.

> 🔐 Never commit your API key to GitHub.

## 📁 Project Structure

```text
The-Guider/
├── index.html      # Page layout and content
├── style.css       # Base styles
├── portal.css      # Sunset Portal theme and assistant styles
├── script.js       # Tool data, search, filters and notes
├── assistant.js    # The Guider robot: chat, voice and offline answers
├── server.js       # Local web server and AI proxy
├── hero.svg        # Hero background artwork
└── favIcon.PNG     # Site icon
```

## 🔧 Customization

**Add a tool** to the `tools` array in `script.js`:

```js
["Tool Name", "https://example.com/", "OSINT & Digital Research",
 "Short description.", "Reference", "keyword, another keyword"]
```

The fields are: name, URL, category, description, investigation type and keywords. Counts on the page update automatically. To give the assistant a specific explanation, add a matching entry to `intro` in `assistant.js`.

**Change the assistant’s personality** by editing the `SYSTEM` prompt in `server.js`.

## 🔒 Privacy and Security

- The server listens only on `127.0.0.1` and serves only an allowlist of files.
- The API key stays on the server and is never sent to the browser.
- Notes stay in your browser. Clearing browser data deletes them.
- With Ollama, chat messages are processed on your computer. With the Claude API, they are sent to Anthropic.
- The page loads fonts, icons and tool favicons from third-party services (Google and cdnjs).

This server is meant for local use. Add authentication and rate limiting before hosting it publicly.

## 🩺 Troubleshooting

| Problem | Solution |
|---|---|
| Assistant says it cannot reach the AI | Check that `node server.js` is running and that Ollama or your API key is set up |
| `fetch is not defined` | Upgrade to Node.js 18 or newer |
| `EADDRINUSE` on port 3000 | Close the other program, or change `PORT` in `server.js` |
| No voice | Check the voice button and your system volume. Available voices depend on your browser |

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push the branch: `git push origin feature/my-feature`
5. Open a Pull Request

## ⚖️ Disclaimer

This project is for **education and lawful research only**. All linked tools are independent third-party services with their own terms and privacy policies, and their availability is not guaranteed. Use them only on systems and information you are authorized to access. Do not use them for stalking, harassment, unauthorized access or exposing private data.

---

⭐ If you find this project useful, please give it a star.
