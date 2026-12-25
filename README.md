# FAZ AI Assistant download

This is version 0.4.0 of a private lab tool. The app is encrypted: ask the person who
sent you here for the download password. This is not a Fortinet product.

## Install or upgrade

You need a server with Debian 13, a user who can run `sudo`, a FortiAnalyzer API key and an
OpenRouter key. Run these two commands on the server:

```bash
curl -fLO https://github.com/dgrozen/faz-ai-download/raw/main/faz-ai-install.sh
sudo bash faz-ai-install.sh
```

The first downloads one file. The second asks for the download password, installs the
Debian packages it needs (git, openssl, python3-venv), asks a few questions (Enter accepts
what is in [brackets]), starts the app and prints its address.

To upgrade, run the same two commands again. It keeps your settings, keys and history.

If `curl` is missing: `sudo apt install curl`. Each question, and the rights that the
FortiAnalyzer key needs, are explained in section 4 of the README that comes with the app:
`sudo less /srv/faz-ai/faz-ai/README.md`.

## Uninstall

```bash
sudo faz-ai uninstall
```

It asks before it removes anything, and offers to delete the downloaded file too.
