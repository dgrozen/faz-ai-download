# FAZ AI Assistant download

`faz-ai.bundle.enc` is version 0.3.2 of a private lab tool. The file is encrypted: ask the
person who sent you here for the password. This is not a Fortinet product.

## Install

You need a server with Debian 13, a user who can run `sudo`, a FortiAnalyzer API key and an
OpenRouter key. Run these on the server, one at a time:

```bash
sudo apt install git curl openssl python3-venv
cd ~
curl -fLO https://github.com/dgrozen/faz-ai-download/raw/main/faz-ai.bundle.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in faz-ai.bundle.enc -out faz-ai.bundle
git clone faz-ai.bundle faz-ai
cd faz-ai
sudo python3 -m faz_install install
```

`openssl` asks for the download password; `bad decrypt` means that it is wrong. The last
command asks a few questions (Enter accepts what is in [brackets]), starts the app and
prints its address. `faz-ai/README.md`, section 4, explains the questions and the rights
the FortiAnalyzer key needs.

## Upgrade

```bash
cd ~
curl -fLO https://github.com/dgrozen/faz-ai-download/raw/main/faz-ai.bundle.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in faz-ai.bundle.enc -out faz-ai.bundle
sudo faz-ai upgrade faz-ai.bundle
```

## Uninstall

```bash
sudo faz-ai uninstall
```

It asks before it removes anything, and offers to delete the download too.
