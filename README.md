# FAZ AI Assistant download

`faz-ai.bundle.enc` is version 0.3.1 of a private lab tool. The file is encrypted: ask the
person who sent you here for the password. This is not a Fortinet product.

You need Debian 13 with `git`, `curl`, `openssl` and `python3-venv`:

```bash
cd ~
curl -fLO https://github.com/dgrozen/faz-ai-download/raw/main/faz-ai.bundle.enc
openssl enc -d -aes-256-cbc -pbkdf2 -in faz-ai.bundle.enc -out faz-ai.bundle
git clone faz-ai.bundle faz-ai
```

Then follow `faz-ai/README.md`, section 4 (section 11 to upgrade). `bad decrypt` means
that the password is wrong.
