# Installation

## What you need

- Windows 10 or 11
- Python 3.9 or newer
- Claude Code, logged in
- Optional: Hermes Agent, if you want your messages from Telegram and voice on the map too

## Install

```
git clone https://github.com/Korvonordico/psyche-map
cd psyche-map
python collegamento/psyche.py install --language en
```

Then open `~/Psyche/psyche-en.html` in your browser. It updates by itself every 15 seconds.

Options you can add to the install command:

| Option | What it does |
|---|---|
| `--hermes` | connects Hermes Agent too (on its first start Hermes asks you to allow the hook: answer yes) |
| `--folder DIR` | where your map lives (default `~/Psyche`) |
| `--time 06:30` | when the morning job runs |
| `--model sonnet` | the Claude model for the morning job; `opus` writes better notebooks and costs more |

## What the install sets up

- a hook in Claude Code that writes your messages to a diary on your PC and passes the closest planets to the AI
  before it answers;
- a Windows task that every morning runs `claude -p` to bring the diary onto the map.

## Update

`git pull`, then run the install command again. Your map and your diary stay as they are.

## Uninstall

```
python collegamento/psyche.py uninstall
```

It removes the hooks and the task. Your data stays in your folder.

## Just want to look?

Open `psyche-en.html` on its own: it shows a few examples and keeps your data in the browser (Import / Export at
the bottom right).
