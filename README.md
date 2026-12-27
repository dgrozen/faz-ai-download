# Install FAZ AI Assistant

FAZ AI Assistant is a web page where you ask questions about your FortiAnalyzer (FAZ) in plain
language. It answers with text, tables and charts made from your FAZ's own logs, and it can
run FAZ reports. You install it on a Linux server of your own.

This is version 0.9.0 of a private lab tool, shared by invitation. It is not a Fortinet product. The app is
encrypted: ask the person who sent you here for the download password.

- [What you need](#what-you-need)
- [Step 1: make the FAZ API key](#step-1-make-the-faz-api-key)
- [Step 2: make the OpenRouter key](#step-2-make-the-openrouter-key)
- [Step 3: install](#step-3-install)
- [Step 4: log in](#step-4-log-in)
- [If something goes wrong](#if-something-goes-wrong)
- [Upgrade and uninstall](#upgrade-and-uninstall)
- [Other ways to install](#other-ways-to-install): in Docker, or on two servers

## What you need

| You need | Details |
|---|---|
| A server | Debian 13, with a user who can run `sudo`. A small virtual machine is enough: 2 CPUs, 4 GB of memory, 10 GB of free disk |
| The download password | From the person who sent you here |
| A FortiAnalyzer | Tested with version 8.0. You need an administrator of it who can make an API key (step 1) |
| An OpenRouter account | [OpenRouter](https://openrouter.ai) gives the app its AI model. It is paid per use (step 2) |

The server must be able to reach:

- your FAZ, on its HTTPS port (443);
- the Internet, on port 443: GitHub, Debian and PyPI (and Docker Hub if you use Docker) to
  install, and `openrouter.ai` all the time.

The people who use the app must be able to reach the server on port 8443.

**What leaves your network:** each question goes to an AI model through OpenRouter, with the
parts of the FAZ data that the answer needs. Before that, the app replaces internal addresses,
device names and user names by made-up ones, and puts the real ones back in the answer you
see. This lowers what the model sees, but it is not a guarantee. Check that your organization
allows it.

## Step 1: make the FAZ API key

The app logs in to the FAZ with an API key. Do this in the FAZ web page, as an administrator
with the `Super_User` profile. Names can differ a little between FAZ versions.

1. Make a profile. Go to **System Settings > Admin Profiles**, choose **Create New** and name
   it, for example `faz-ai`. Set everything to **Read-Only**, except these three, which must be
   **Read-Write**: **Log View**, **Reports** and **Run Reports**.
2. Make the user. Go to **System Settings > Administrators**, choose **Create New > REST API
   Admin** and name it, for example `faz-ai`:
   - **Admin Profile:** the profile you just made.
   - **JSON API Access:** **Read-Write**.
   - **Administrative Domain:** all ADOMs.
   - **Trusted Hosts:** the address of the server where you install the app, if you want the
     key to work only from there.
3. Get the key. If the FAZ does not show it when you save, edit the user again and choose
   **Regenerate API Key**. Copy it now: the FAZ shows it only once.

Why it needs to write: on a FAZ, a log search or a report is started by "adding" it. The app
never changes devices, policies or your existing reports.

## Step 2: make the OpenRouter key

1. Make an account at [openrouter.ai](https://openrouter.ai) and add some credit. A few dollars
   are enough to try the app. Each answer shows what it cost.
2. Create an API key there, and give it a credit limit, so that it can never cost more than
   you want.

## Step 3: install

Run these two commands on the server:

```bash
curl -fLO https://github.com/dgrozen/faz-ai-download/raw/main/faz-ai-install.sh
sudo bash faz-ai-install.sh
```

The first one downloads one file (if `curl` is missing: `sudo apt install curl`). The second one
asks for the download password and then a few questions. **Press Enter to accept what is in
[brackets].**

| Question | What to answer |
|---|---|
| What runs on this server? | Enter, for everything. See [Two servers](#two-servers) for the others |
| How should it run? | Enter, for directly on the server. See [In Docker](#in-docker) for the other |
| Which account should run the app? | Enter. The app gets its own account, `faz-ai`, that nobody logs in to |
| Verify the FAZ's TLS certificate? | `n` if your FAZ has the certificate it came with (self-signed). Otherwise Enter |
| FAZ address | The name or address of your FAZ, without `https://` |
| FAZ API key | The key from step 1. It does not show as you paste it |
| OpenRouter API key | The key from step 2. It does not show either. In Docker, the next question comes first |
| Web login mode | `password`: one password that everybody shares. `os`: each person uses their Linux account on this server |
| Web password | With `password`: choose one of at least 12 characters |
| Administrators | With `os`: who may change the app's settings |
| Web listen address | Enter, for this server's own address |
| All others | Enter |

You don't have a key yet? Press Enter to skip it. The app then starts, but refuses questions
until you add the key with `sudo faz-ai setup`. (With [two servers](#two-servers), the FAZ server
needs its key at once.)

The installer ends by starting the app. It prints the address of the page, how to log in, and
what is still missing. The app starts by itself when the server starts.

## Step 4: log in

1. Open the address in a browser, for example `https://192.0.2.10:8443`.
2. The browser warns about the certificate, because the app made its own. Accept the warning.
   You can add your own certificate later on the **Settings** page.
3. Log in, and ask something easy, for example: *Which devices send logs to this FAZ?*

**Help** at the top of the page opens the user guide and the administrator guide.

On the server, `sudo faz-ai status` always says whether the app is running, where, and what is
missing.

## If something goes wrong

| What you see | What to do |
|---|---|
| "That password is wrong" | It is the download password, not a password of yours. Ask for it again |
| The connection to the FAZ fails | Check the address, and that the server can reach it. If the FAZ has a self-signed certificate and you did not answer `n` to "Verify the FAZ's TLS certificate?": answer `n` to "Try a different address or key?", run `sudo faz-ai setup` and answer `n` to that question |
| The FAZ refuses the key | Check **JSON API Access** and **Trusted Hosts** of the API user in step 1 |
| Questions fail with "Access denied" or "no permission" | One of the three Read-Write rights of step 1 is missing |
| The app does not start | `sudo faz-ai logs` shows its last messages, `sudo faz-ai setup` changes the settings |
| The page does not open | Is a firewall blocking port 8443? Use the address that the installer printed, not another name for the server |
| The installation stopped half-way | Run `sudo bash faz-ai-install.sh` again. If it says that the app is already installed, run `sudo faz-ai setup` |

## Upgrade and uninstall

**Upgrade:** run the two commands of [step 3](#step-3-install) again. The installer finds the
app and offers the upgrade. Settings, keys and chats stay.

**Uninstall:**

```bash
sudo faz-ai uninstall
```

It deletes the app, its settings and keys, and all conversations. It says so first, and does it only
when you type `yes`. Charts and reports that you saved to the FAZ stay there. If you chose an
account of your own to run the app, that account and its conversations stay too.

## Other ways to install

### In Docker

Answer `2` to "How should it run?". Everything else is the same, and `sudo faz-ai` works the
same. Choose this if you prefer to keep apps in containers. If Docker is missing, the installer
offers to install it. It needs about 1 GB of disk space, and building the image takes a few minutes.

Docker opens port 8443 even if `ufw` or another firewall on the server blocks it. The
administrator guide says how to limit it.

### Two servers

One server holds the FAZ key and talks to the FAZ. The other one has the web page, the
OpenRouter key and the chats. So the server that people connect to does not have the FAZ key.
Both need Debian 13, and each one can use Docker or not.

1. **FAZ server first.** Run the two commands of [step 3](#step-3-install) and answer `2` to
   "What runs on this server?". At the end it writes the file `faz-ai-connect.json` in your
   home directory, and shows the command that copies it to the other server.
2. **Copy the file, then delete it here.** Treat it like a password:

   ```bash
   scp ~/faz-ai-connect.json USER@WEB-SERVER:
   rm ~/faz-ai-connect.json
   ```

3. **Web server.** Run the same two commands there and answer `3`. It finds the file, checks
   the connection, and asks the other questions.

The web server must reach the FAZ server on port 8444. Nobody else needs that port, so limit it
in your firewall. To upgrade, start with the FAZ server.
