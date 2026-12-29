<p align="center"><img src="images/icon.png" width="88" alt="Duet icon"></p>

<h1 align="center">Duet</h1>

<p align="center"><b>Ask Claude, Gemini, ChatGPT, Grok and a model on your own PC the same question.<br>They answer, critique each other, and hand you one combined answer.</b></p>

<p align="center">
<a href="https://github.com/elevated1204/duet-releases/releases/latest"><b>Download for Windows</b></a> ·
<a href="#install">Install</a> ·
<a href="#what-it-can-do">What it can do</a> ·
<a href="#new-in-030">New in 0.3.0</a> ·
<a href="https://github.com/elevated1204/duet-releases/issues">Report a bug</a>
</p>

![Four models' positions after a debate, with the combined answer below](images/combined-answer.png)

Duet is a free Windows desktop app. It works through the AI apps you already sign in to, so it uses the plans you already pay for. ChatGPT and Grok can use an API key instead. You only need one model to start.

*Screenshots use sample chats.*

## What it can do

### Let the models argue it out

Light one key under the message box to ask one model. Light two or more and they work together:

1. Each model answers on its own.
2. They critique each other's answers, for as many rounds as you choose.
3. One of them writes a single combined answer. The whole debate stays above it if you want to read it.

Here, asked which database a small shop should use, ChatGPT picks Postgres and the local model argues for SQLite:

![ChatGPT and a local model giving opposite answers side by side](images/debate.png)

### Make things you can use, not just read

Ask for a checklist, tracker, calculator or quiz and it opens beside the chat as a working page. What you tick and type is saved, and you can ask for changes.

![A camping checklist made by Claude, open beside the chat](images/artifact.png)

### Share one memory between models

Tell one model something once and the others can use it too. You can see where each memory came from, choose which models may read it, and edit or delete it.

![The memory view, with sample memories placed on a loop](images/memory.png)

### Run a model on your own PC

Download a model inside Duet and chat with it at no cost per message. It can search the web, work with files and run commands. It can also take over when a cloud model reaches its usage limit.

### Watch them work

Each model has its own colour and a live lane that moves while it works. Put the lanes down the side or across the top, or combine them into one braid.

![Four models woven into one braid across the top of the window](images/lanes.png)

### Put agents to work

Big job? A model can split it up and hand the parts to agents, even on other models. Station shows who started each agent, what it's doing right now and a running log. You can switch off web, files or commands for the agents Duet runs.

Here, Claude is planning a vegetable garden with one agent on Gemini and another on the local model:

![Station, with lines from Claude to two agents it started, and a live log](images/station.png)

*To let Claude do this, turn on **Cloud models start agents through Duet** in **Matrix → Agent behaviour**. Two agents run at once; any others wait their turn.*

### Take it with you

Use Duet from your phone while your PC does the work. Your chats, debates and artifacts are all there, over your home Wi-Fi or Tailscale. Use your phone's browser or the Android app.

<p align="center">
<img src="images/phone-debate.png" width="30%" alt="A debate's combined answer on a phone">
<img src="images/phone-artifact.png" width="30%" alt="The camping checklist open on a phone">
<img src="images/phone-menu.png" width="30%" alt="Duet's menu on a phone, with chats, artifacts and Station">
</p>

To set it up, go to **Settings → Phone**, turn on **Use Duet from my phone** and choose **Pair a phone**. Scan the code with your phone and type the six digits.

### And the everyday things

- Attach files, or paste a screenshot
- Give a chat its own project folder to work in
- Press `Ctrl+Alt+D` to ask from any app
- Save prompts and reuse them by typing `/`
- Search all your chats, or find words inside one
- See your token use and how close you are to your plan's limits
- Export a chat as Markdown or PDF
- Back up everything to one file, and restore it on another PC

## Install

**You need:** Windows 10 or 11 (64-bit), and at least one model from the table below.

**1. Download Duet.** Open the [latest release](https://github.com/elevated1204/duet-releases/releases/latest) and download `Duet-Setup-….exe`.

**2. Run it.** Windows may say "Windows protected your PC", because the installer isn't code-signed yet. If you downloaded it from this page, choose **More info**, then **Run anyway**. It installs for your account only and doesn't need administrator rights.

**3. Set up the models you want.** Run these in PowerShell. You only need the ones you'll use.

| Model | Install | Sign in | Account |
|---|---|---|---|
| **Claude** | `irm https://claude.ai/install.ps1 \| iex` | `claude auth login` | A paid Claude plan or a Console account ([guide](https://code.claude.com/docs/en/setup)) |
| **Gemini** | `irm https://antigravity.google/cli/install.ps1 \| iex` | `agy` | A Google account ([guide](https://antigravity.google/docs/install?tab=cli)) |
| **ChatGPT** | `npm install -g @openai/codex` (needs [Node.js](https://nodejs.org)) | `codex login` | A ChatGPT plan ([guide](https://github.com/openai/codex)), or an API key with nothing to install |
| **Grok** | See the [Grok Build guide](https://docs.grok.com/build/overview) | `grok login` | An xAI account, or an API key with nothing to install |
| **Local** | Download a model in Duet, under **Models** | None | None. A graphics card with plenty of memory helps a lot |

Open a new PowerShell window after installing one of these, so Windows can find the new command.

**4. Open Duet and choose your models.** Duet shows which ones are ready. You can change this later in Settings.

![The Choose your models window, showing which models are ready](images/choose-models.png)

**5. Ask something.** Light two keys under the message box, type a question and press Enter.

Duet keeps itself up to date. You can turn that off in **Settings → Updates**.

## New in 0.3.0

- **[Duet on your phone](#take-it-with-you)**, in the browser or the Android app
- **Clearer debates:** answers side by side, a tag for who agrees or changed their mind, and an early finish when everyone agrees
- **[Station](#put-agents-to-work)**, for watching models and the agents they start
- **Continue:** pick up a reply that was cut off, or have it carry on when a usage limit resets
- **A model for each chat:** choose which Claude, Gemini or ChatGPT model answers
- **Read aloud**, your own colour for each model, and a Status page for everything Duet runs
- **Strata:** a new engine for local models that Duet can install for you. It replaces Ollama: if your model came from there, Duet helps you pick a new one

**0.3.3** fixes long chats that could stop with "Prompt is too long". Models are now sent only the memories that changed, so chats fill up much more slowly, and a chat that does get too full is retried by itself.

**0.3.2** fixes Edit, which could do nothing on the chat you had open after something changed on another screen.

**0.3.1** fixes one bug: opening Duet while it was already open closed it. Now the open window comes forward.

Every version's changes are on the [releases page](https://github.com/elevated1204/duet-releases/releases).

### Try new features early

Beta versions get new features first and may have more bugs. To join, turn on **Settings → Updates → Get beta updates**. If you turn it off again, you keep your beta until the next regular version.

**In the 0.4.0 beta now:**

- **Auto:** Duet decides who answers. One model reads your message first and answers simple questions alone. For a bigger decision it starts a debate, and it splits a large job between several models. A line under your message says what it chose, and you can overrule it. Turn it on with the **Auto** key beside the models, or press Ctrl+Shift+D.
- **Branch a chat:** try another direction without losing the first one. **Branch**, under any finished reply, starts a new chat with everything up to that reply. The original stays as it was.
- **Chat groups:** sort your chats into groups you name yourself. The rest are listed by date, and pinned chats stay on top. Right-click a chat to move it to a group, or drag it there. On your phone, use the **⋯** button.
- **Look at your screen:** ask Claude, Gemini, ChatGPT, Grok or a local model that reads pictures about something on your screen, and it can take a picture of a window or a whole monitor. Duet shows you the picture and asks before a model gets it, unless you've given the models full access. An allowed picture goes to that model's company, like a file you attach. Gemini's own app also keeps a copy on your PC. With a local model, the picture stays on your PC. Local models need llama.cpp with a vision file, or a Strata preset with pictures on. You can turn it off in **Settings → Models**. It hasn't been tested with ChatGPT yet.
- **A shorter main bar:** the panels you open less often are under **More**. Pin the ones you want to keep on the bar.
- **On your phone:** tap a suggested message to use it, and put an artifact on your home screen with its own icon. The icon needs version 1.14 of the Android app.
- **Easier to answer and set up:** questions from a model are one plain sentence, and Alt+Y or Alt+N answers them. Settings are saved as you change them.
- **Easier to read:** the small grey text is brighter, the Allow button is bright green, and **Settings → Appearance** has a wider chat for big windows.
- **Going back from a bad update:** if a new version can't start twice in a row, Duet offers the version before it. You can also go back yourself in **Settings → Updates**. Your chats and settings stay.
- **GitHub Copilot** as an extra model. It hasn't been tested with a live plan yet.

## Privacy and safety

- **Where your data is:** chats, memories and settings are stored on your PC, in `%APPDATA%\Duet`. There's no Duet account.
- **What gets sent:** your messages, attachments and shared memories go to the cloud models you use, under those companies' own terms. In a debate, each model also sees the others' answers.
- **API keys** are encrypted with Windows' own protection and are left out of backups.
- **What cloud models may do:** by default, Claude asks before it runs a command. You can change what models may do in **Settings → Models**. Gemini and ChatGPT can't ask in the middle of a reply, so by default they can edit files in your workspace and project folder. Gemini can't run commands unless you choose Full access.
- **The local model can run commands on your PC without asking.** To approve each one, or turn its tools off, go to **Models → Access**.

## If something isn't working

| Problem | Try this |
|---|---|
| A model shows as not found | Open a new PowerShell window and run its sign-in command from the table above. Then restart Duet. |
| A model stopped answering | It may have reached its plan's limit. The bottom of the sidebar shows your usage. |
| The local model is slow, or won't load | Try a smaller model. It may not fit in your graphics card's memory. |

Still stuck? [Open an issue](https://github.com/elevated1204/duet-releases/issues) with your Duet version and what happened. Issues are public, so leave out anything private.

---

This repository holds Duet's installers and updates; the source code isn't published here. Duet is an independent project and isn't affiliated with Anthropic, Google, OpenAI, xAI or GitHub.
