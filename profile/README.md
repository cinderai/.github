<div align="center">

# Cinder

**A Discord cat girl who lives on your own hardware.**

She chats, remembers, reacts, draws, joins voice calls, and can use her own Linux desktop. Everything runs on your machines with models you pick.

</div>

## Install

One line, on the machine she should live on:

```sh
curl -fsSL https://raw.githubusercontent.com/cinderai/cinder-installer/main/install.sh | sh
```

It's the same line in bash, zsh, fish and dash. You get a window if there's a display. On a server, over SSH, or in a VM with no screen it switches to a full screen terminal UI on its own. Nothing gets installed until you confirm on the review step.

| flag | what it does |
|---|---|
| `--gui` | the window only, with a clear error if it can't open |
| `--tui` | the terminal UI, even when there's a display |
| `--text` | plain questions, for screen readers and basic terminals |
| `--answers FILE --yes` | unattended install from an answers file |
| `--test` | click through everything, nothing is changed |

Add flags after `-s --`, like `curl -fsSL .../install.sh | sh -s -- --tui` (plain `| sh --test` won't work, sh eats the flag). Single dash (`-tui`, `-gui`) works too.

The installer looks for servers you already have (Ollama, Whisper, image and voice servers) and lets you pick them with one keypress, or install things locally, or use an online provider. It can also install onto another machine over SSH.

More: [cinder-installer](https://github.com/cinderai/cinder-installer)

## Just want a container?

Docker and Podman both work, rootless included:

```sh
git clone https://github.com/cinderai/cinder
cd cinder
sh container/run.sh
```

The first run writes `container/cinder.env` and stops. Fill in your Discord token, run the same line again. It uses Docker when it's there and Podman otherwise (`env CINDER_ENGINE=podman sh container/run.sh` to force Podman). Add `--ollama --whisper` to run the models in containers too, and `--gpu` for NVIDIA. There's a compose file for `docker compose` and `podman compose`, and a Quadlet unit for running her as a systemd user service. See [container docs](https://github.com/cinderai/cinder/blob/main/docs/CONTAINERS.md).

## Make her yours

Her name, personality, which servers and channels she answers in, which tools she may use, which models she talks to, how often she speaks up: all of it is config, no code editing. Check your setup any time:

```sh
./cinder config check
```

It lists every problem at once in plain words and shows which features are on or off. Start with the [config guide](https://github.com/cinderai/cinder/blob/main/docs/CONFIG.md).

## The repos

| repo | what it is |
|---|---|
| [cinder](https://github.com/cinderai/cinder) | The bot itself, in C#. Discord chat and voice, memory, tools, the dashboard API. |
| [cinder-ui](https://github.com/cinderai/cinder-ui) | The Python side: dashboard pages, her persona and look, the image / Whisper / voice services, training. |
| [cinder-browser](https://github.com/cinderai/cinder-browser) | A small Brave/Chromium extension so she can read and click web pages. |
| [cinder-installer](https://github.com/cinderai/cinder-installer) | The guided installer: window, terminal UI and unattended mode. |

```
          Discord
             |
        cinder (bot)  <-- bridge --> cinder-browser
             |
        cinder-ui (dashboard, persona, services)
             |
   Ollama, Whisper, image and voice servers
```

Clone `cinder` and `cinder-ui` side by side, the bot reads files from its neighbour.

## What you need

- Linux (the installer and containers target it)
- A Discord bot token
- Somewhere to run a chat model: your own Ollama, a GPU box, or an online provider. A small CPU-only box works with a small model, it's just slower.

## How it was made

About half of this project was written by AI (Claude), with sev steering, testing and deciding what to build. It's tested and it runs a real bot every day, but expect rough edges, and read the code before you trust it with anything important.

## Contributing

Each repo has a CONTRIBUTING.md. Changes go in through pull requests.
