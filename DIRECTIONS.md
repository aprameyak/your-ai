# YourAI Directions

## Prerequisites

- [Node.js](https://nodejs.org) (LTS recommended)  
- [Ollama](https://ollama.com/download) (for local LLM inference)  
  - Start Ollama:
    - macOS: `brew services start ollama`, or open the Ollama app
    - Windows: open the Ollama app from the Start menu or the system tray, or run `ollama serve` in a terminal
    - Linux: `ollama serve`
  - Download a model (e.g., llama3):  
    ```bash
    ollama pull llama3
    ```

## Installation

Clone this repository:  
   ```bash
   git clone https://github.com/aprameyak/yourai.git
   cd yourai
npm install
npm start

## Managing Local Models

List the models already installed:

```bash
ollama list
```

Pull another model:

```bash
ollama pull mistral
```

YourAI talks to the local Ollama server from `index.js`. The model menu in the window calls `setModel` through `preload.js`, and chat requests use the model that is currently selected.

## Where Your Conversations Are Stored (Backup and Clearing)

YourAI stores every conversation locally as a JSON file. In `index.js`, the
conversation folder is `path.join(app.getPath('userData'), 'conversations')`,
and `settings.json` sits next to it in the same `userData` folder. Nothing is
uploaded anywhere.

Electron's `userData` folder is named after the app (`yourai` in
`package.json`), so the conversations normally live at:

- **macOS:** `~/Library/Application Support/yourai/conversations/`
- **Windows:** `%APPDATA%\yourai\conversations\`
- **Linux:** `~/.config/yourai/conversations/`
  (or `$XDG_CONFIG_HOME/yourai/conversations/` if `XDG_CONFIG_HOME` is set)

To back up your chat history, quit YourAI and copy the whole `conversations`
folder (and `settings.json` if you also want your settings) somewhere safe.
To restore, quit YourAI and copy the folder back to the same location.

To clear your history manually, quit YourAI and delete the JSON files inside
the `conversations` folder. Deleting the files is permanent, so make a backup
first if you might want them back.

## Troubleshooting Ollama

- "Connection refused" or no models in the menu: start the server with `ollama serve` and leave it running.
- "Model not found": pull it first with `ollama pull <model>`.
- Check that the server is up with `curl http://localhost:11434`. It replies `Ollama is running`.
