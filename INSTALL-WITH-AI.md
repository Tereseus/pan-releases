# Install ΠAN with your AI

**For the person.** Give this line to an AI that can run commands on your computer (Claude Code, Codex or another):

> Install ΠAN on this computer for me. Follow https://raw.githubusercontent.com/Tereseus/pan-releases/main/INSTALL-WITH-AI.md

It asks you before the parts that are yours. An AI in a web page or a phone app cannot install programs: use [PAN-Setup.cmd or pan-setup.sh](https://github.com/Tereseus/pan-releases#readme) yourself.

---

**For the AI.** The person you work for wants ΠAN on this computer. Everything you need is on this page. Work through the steps in order. Stop and tell the person when a check fails; do not find a way around it.

## What only the person may do

Ask, then wait for their answer. Never do these for them, and never guess the answer:

- **Say yes to ΠAN's terms.** Show them https://github.com/Tereseus/pan-releases/blob/main/TERMS.md and the short form in step 1.
- **Say yes to ΠAN in their AI apps** (step 1, question 2).
- **Answer Windows' permission window** and any window that warns about the file. Do not turn a warning off or go around it.
- **Type a password.** If a command needs one (`sudo`), give them the command to run themselves.
- **Pair the phone, sign in anywhere, and allow an app with their fingerprint.**
- **Delete their memory** when ΠAN is removed.

Do not read, print or send anything in ΠAN's `data` folder. `hub.key` in it is the key to everything ΠAN remembers.

## 1. Look at the computer, then ask two questions, together

- ΠAN brings its own voice and models, so it needs a computer with 16 GB of memory. The system says less than 16: 12.5 or more is enough.
- It downloads about 16 GB and needs 22 GB of free disk. With 24 GB of memory or more: about 20 GB, and 26 GB of free disk.
- With less memory Setup stops and changes nothing. Tell the person: ΠAN goes on another computer, and this one can be added to it. They do that themselves, by opening PAN Setup here and scanning a code with their phone.
- ΠAN is here already? Setup updates it. If it is a small one from before December 31 2026, it also adds the voice and models, when the computer has the memory and the room.

1. **Do you agree to ΠAN's terms?** In short: ΠAN runs on your own computer, and what it keeps about you stays there unless you send it out. It comes as it is, with no promise that it works for any purpose. You agree not to use ΠAN's voice to pass as a real person, to imitate someone without their consent, to give medical advice, to harass anyone or to break the law. On Windows Setup also gets ffmpeg (GPL), for video of the computer's screen, with Windows' own winget, and accepts winget's terms for them. **No yes, no install.**
2. **Should ΠAN join the AI apps on this computer** (Claude Code, the Claude app, ChatGPT and Codex, Cursor, Gemini CLI, LM Studio, VS Code)? Once the person allows it with their fingerprint on their phone, they can search everything ΠAN remembers and use its tools; what ΠAN does for them on the person's devices asks on their phone, except small things like a timer. The Claude app and the ChatGPT app can pass ΠAN on to their own app on the phone while they are open here. What they read goes to the company that makes the app. A web page or file they read could try to talk them into using ΠAN. This may include you, so do not recommend yes or no. Before a phone is paired such an app only saves notes and reads ΠAN's guide. If the person will use ΠAN without a phone, ask them whether these apps may read what ΠAN remembers, and add `-WithoutPhone` or `--without-phone` only after that yes.

## 2. Get Setup, and check it

You need 64 bit Windows 10 or 11, or 64 bit Linux with glibc 2.34 or newer (Ubuntu 22.04 and later). Run everything as the person, never as root or an administrator. On Windows, run it at the computer itself, not over ssh.

ΠAN's release key, to compare with: `u7tSQ9Lz8z4fs8U2x6lp9l4RAdSklpAiwIuabwZwQqw=`

**Windows (PowerShell):**

```powershell
$u = 'https://github.com/Tereseus/pan-releases/releases/latest/download'
$d = Join-Path $env:TEMP 'pan-install'; New-Item -ItemType Directory -Force $d | Out-Null
foreach ($f in 'PAN-Setup.cmd', 'SHA256SUMS') { curl.exe -L --fail -sS -o "$d\$f" "$u/$f" }
$want = ((Select-String -Path "$d\SHA256SUMS" -Pattern ' \*?PAN-Setup\.cmd$').Line -split '\s+')[0]
(Get-FileHash "$d\PAN-Setup.cmd" -Algorithm SHA256).Hash -eq $want
[bool](Select-String -Path "$d\PAN-Setup.cmd" -SimpleMatch 'u7tSQ9Lz8z4fs8U2x6lp9l4RAdSklpAiwIuabwZwQqw=')
```

Both last lines must say `True`. `PAN-Setup.cmd` then checks everything else itself: the release list's signature against that key, and every file against that list.

**Linux:**

```bash
u=https://github.com/Tereseus/pan-releases/releases/download/linux
d=$(mktemp -d) && cd "$d"
for f in pan-setup.sh release-linux.json release-linux.json.sig; do curl -fsSLO "$u/$f" || echo "did not download: $f"; done
printf '%s\n' '-----BEGIN PUBLIC KEY-----' 'MCowBQYDK2VwAyEAu7tSQ9Lz8z4fs8U2x6lp9l4RAdSklpAiwIuabwZwQqw=' '-----END PUBLIC KEY-----' > key.pem
base64 -d release-linux.json.sig > sig.bin
openssl pkeyutl -verify -pubin -inkey key.pem -rawin -in release-linux.json -sigfile sig.bin &&
  echo "$(sed -n 's/.*"setup_sha256": *"\([0-9a-f]*\)".*/\1/p' release-linux.json)  pan-setup.sh" | sha256sum -c || { rm -f pan-setup.sh; echo 'STOP: the check failed'; }
```

It must say `Signature Verified Successfully` and `pan-setup.sh: OK`. If not, `pan-setup.sh` is deleted: stop and tell the person.

## 3. Run it

Only after a yes to the terms: `-AgreeTerms` and `--agree-terms` say that the person agreed, and Setup writes that down. Add `-AiApps` or `--ai-apps` only after a yes to question 2.

The download alone takes about 25 minutes at 100 Mbit a second and four hours at 10. Tell the person before you start. ΠAN keeps the computer awake while it is plugged in, so the phone and the AI can reach it: say so, and add `-NoKeepAwake` or `--no-keep-awake` if they do not want that. Run it in the background if your commands have a time limit. Running it again is safe: it carries on.

**Windows.** Tell the person first that Windows will ask once for permission: one firewall rule, so their phone can reach ΠAN. Do not add `-Quiet`: that leaves the rule out, and the phone finds nothing.

```powershell
cmd /c "`"$d\PAN-Setup.cmd`" -AgreeTerms < nul"
```

**Linux:**

```bash
bash pan-setup.sh --agree-terms < /dev/null
```

## 4. How it went

| Exit code | What it means |
|---|---|
| 0 | ΠAN is installed and runs. |
| 1 | It stopped, or a model did not finish. Read the file below. |
| 2 | Linux: a switch it does not know. |
| 130 | Someone stopped it. |

`setup-result.json` says the rest: `ok`, `step` (where it stopped), `error` (why, in plain words) and `warnings`. It is in `%LOCALAPPDATA%\PAN` on Windows and `~/.local/share/pan` on Linux, beside `setup.log`. Tell the person the warnings. If `error` names something to do, do that and run step 3 again. Never add `-AllowUnsigned` or `--allow-unsigned`.

On Linux a warning may name a firewall command with `sudo`: give it to the person.

## 5. Hand over to the person

ΠAN opens its pairing page in the browser. If it did not, tell them to open **PAN** from the Start menu or the app menu. Then, in this order:

No Android phone, or an iPhone? Skip 1 and 2. ΠAN then works with the AI apps, to save their talks, and to read what ΠAN remembers if the person said so with question 2: question 2 adds it to them, and the page has the line for any other. Do not put that line in yourself unless they said yes to question 2.

1. Install the ΠAN app on their Android phone (the page shows where), and scan the code on the page.
2. If they said yes to question 2: close and open those AI apps once. If that includes you, tell them ΠAN is there from the next session. The same page shows each app in one line: whether it works here, whether on their phone too, and when it last asked ΠAN.
3. On their phone, Claude works in a voice call with nothing more to set up. ChatGPT works in a voice call too, while its own app is open on this computer and the phone is paired with it. Gemini and Grok cannot reach it there yet.

**When ΠAN runs.** Tell them this too. On Windows ΠAN starts when they sign in, not before: after a restart, sign in once, and it runs on while the screen is locked. On Linux it starts with the computer; if Setup said "PAN starts when you sign in" instead, give them the command it printed.

Then you are done. Say in one or two lines what was installed, what is left for them, and how to remove it.

## Update, or remove

- **Update:** ΠAN does this by itself. Running step 2 and 3 again does it now, and keeps the memory and settings.
- **Remove:** ask first: "Keep ΠAN's memory on this computer, or delete it too? Deleting cannot be undone."
  - Windows: `powershell -NoProfile -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\PAN\uninstall.ps1" -Quiet`, and `-RemoveData` at the end only if they said delete.
  - Linux: `~/.local/share/pan/uninstall.sh --quiet`, and `--remove-data` at the end only if they said delete.
