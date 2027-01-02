# ΠAN

You started something on another computer, in another app or with another AI. ΠAN finds it and brings it to you.

| Memory | Situational state | Your computers on your phone |
| --- | --- | --- |
| ![Memory, with a line from a talk with an AI](docs/img/readme-memory.jpg) | ![Where you are, what you are doing, who you are with, how urgent it is and how likely ΠAN is to speak up](docs/img/readme-now.jpg) | ![A computer's desktop on the phone, in phone size, with a keyboard button](docs/img/readme-screens.jpg) |

| How it listens | It asks first | Forgets when you say so |
| --- | --- | --- |
| ![The choices behind the microphone button](docs/img/readme-mic.jpg) | ![A question that says in plain words what an AI wants to do, waiting for a fingerprint](docs/img/readme-ask.jpg) | ![The question before everything found is deleted](docs/img/readme-delete.jpg) |

- Control all of your computers from your phone. Open their screens, type on them, run things on them.
- Do everything by phone: your computers, calls, texts, apps, photos, lights. Ask your AI, or tap it yourself.
- Your AI works on any of your computers: it finds files, runs commands and long jobs, and tells you how far they are.
- It remembers. Your phone can listen and take pictures, and so will the medallion, which is coming. Your talks with your AI are kept. Your computer keeps it all, and you can search it.
- It knows your situational state: where you are, what you're doing, who you're with, how urgent it is.
- Coming: it speaks up by itself when it has something for you.
- Use more than one AI: ChatGPT, Claude, your own local model. They share the same memory.
- You have full control: what it keeps, who reads it, what it may do. Delete what you want.

## How you use it

![Hold the power button, your AI opens, say what you want, ΠAN does the work, give your fingerprint when it is needed, and it tells you it is done](docs/img/readme-steps.png)

What else you can ask:

![Your memory, status reports on long jobs, your other MCPs, always on for your situational state, a look at things through the camera, all your AIs sharing one memory and asking each other, messages and calls with your family on your ΠAN, and with friends who have their own ΠAN](docs/img/readme-more.png)

## How it fits together

![With you: your phone, and later the medallion, you talk or type. On the internet: Claude or ChatGPT, best for voice calls, connected to ΠAN by MCP. At your home: ΠAN on your computer that stays on, your own local model, your computers, your lights and plugs. Your phone also reaches home straight, over the encrypted link of ΠAN](docs/img/readme-how.png)

**Which voice?** For talking, use Claude or ChatGPT if you can. Their live voice is much better than a local one today: you can interrupt it, and it sounds natural. ΠAN gives it your memory and your devices. A local model works too, when you want to keep it at home.

**Start it with the power button.** In your phone's settings, under Default apps, pick Claude as the digital assistant app. Then hold the power button and talk. ChatGPT can be picked too, but its talk from the button reaches ΠAN only at [a public address](MORE.md#a-public-address). Many phones come with Gemini there, which can't use ΠAN in a call yet.

**One connection is enough.** Your AI can run commands on your computers, so it can use the programs you already have there. It can even start another AI in a terminal, like Claude Code or a program with your own local model, and that one uses the MCP servers you set up for it there. Such a command asks for your fingerprint.

## ΠAN Link

Your phone and your computers reach each other over ΠAN's own encrypted link, built on WireGuard. No account, no SSH, no remote desktop to set up. Away from home it works when your router lets it in; Setup asks the router for you.

A local model needs nothing more. A cloud AI like ChatGPT or Claude runs on its maker's computers, and those can only call ΠAN directly at a public address. Set up your own if you can: it is faster, and a call with your AI can do more. Without one it still works, but slower, because your phone or your computer passes things on. [How that works](MORE.md#a-public-address)

## Three sizes of AI

Open a card to see what is in it.

<table>
<tr>
<td width="33%" valign="top">
<h3>Small</h3>
On your phone
<details>
<summary>Open</summary>
<ul>
<li>Zipformer: hears your words</li>
<li>Smart Turn: knows when you are done talking</li>
<li>YAMNet: hears that it's only music</li>
<li>Supertonic 3: ΠAN's voice</li>
</ul>
</details>
</td>
<td width="33%" valign="top">
<h3>Medium</h3>
On your computer, comes with ΠAN
<details>
<summary>Open</summary>
<ul>
<li>Gemma 4 E2B: sorts your memory, answers simple questions</li>
<li>Qwen3.5 4B: reads a whole talk for your situational state</li>
<li>Syrinx, ΠAN's own tuned model: talks with you</li>
<li>Qwen3 Embedding: finds things in your memory</li>
<li>Moondream: says what is in a photo</li>
<li>Parakeet and Whisper: hear you a second time, more exactly, in many languages</li>
<li>3D-Speaker: tells voices apart</li>
</ul>
</details>
</td>
<td width="33%" valign="top">
<h3>Large</h3>
Your choice
<details>
<summary>Open</summary>
<ul>
<li>Your own local model, like a 120 billion parameter one on a strong computer</li>
<li>ChatGPT</li>
<li>Claude</li>
<li>Any other AI app that uses MCP</li>
<li>Any model on OpenRouter</li>
</ul>
</details>
</td>
</tr>
</table>

## Requirements

| | Needs |
| --- | --- |
| Computer that stays on | Windows 10 or 11, or Linux (64 bit). At least 16 GB of RAM. |
| First installation | Setup downloads about 16 GB and needs 22 GB of free disk space. If it detects 24 GB of RAM or more, it downloads about 20 GB and needs 26 GB free. |
| Phone | Android 12 or later, 64-bit ARM. About 1 GB of free space |
| Large model | Your own local model on a computer strong enough for it, or your plan with ChatGPT or Claude |
| Other computers | Windows 10 or 11, or Linux with X11. No Mac yet |

No phone? The AI apps on your computer can still save to the memory, and read it if you say so in Setup.

## Installation

![Three steps: press Install on your computer, scan two codes with your phone, tap Turn it on](docs/img/readme-install.png)

1. Download and open Setup, then press Install.
   - Windows: `PAN-Setup.cmd` from the [release page](https://github.com/Tereseus/pan-releases/releases/latest). If Windows warns you: More info, Run anyway.
   - Linux: `pan-setup.sh` from the [Linux release](https://github.com/Tereseus/pan-releases/releases/tag/linux). Run `bash pan-setup.sh`.
2. Scan two codes with your phone. The first gets the app, the second connects it.
3. Tap Turn it on.

Another computer: open the same Setup there and pick "Add this computer to my ΠAN" at the top.

Or let your AI install it. Give this line to Claude Code, Codex, or your own local model in a program that can run commands:

```
Install ΠAN on this computer for me. Follow https://raw.githubusercontent.com/Tereseus/pan-releases/main/INSTALL-WITH-AI.md
```

## Works with

- Your own local model: in apps that use MCP, like LM Studio, or with Ollama as ΠAN's own smart model
- Claude: voice calls, and on your computer
- ChatGPT: voice calls, and on your computer. Keep its app open there, and pair your phone with it in ChatGPT
- OpenRouter: you talk with ΠAN itself
- Gemini and Grok: not in voice calls yet

## Privacy

- ΠAN stores your memory on your computer. If you connect a cloud AI, its provider receives what you allow it to read. [What leaves your home](MORE.md#what-leaves-your-home)
- When listening is on, ΠAN saves what everyone says at home by default. You can change this in Settings. Ask before recording others.
- Money apps are locked. Deleting, buying and posting need your fingerprint.
- One of your devices that reads far more than usual is stopped until you give your fingerprint.

[More about ΠAN](MORE.md): more computers, phone access, what leaves your home, a lost phone.

The pictures show made-up people and a made-up computer.

## For developers

[docs/DEVELOPERS.md](https://github.com/Tereseus/pan-source/blob/main/docs/DEVELOPERS.md). Read its first note before opening this checkout in an AI program.

## License

[GNU Affero General Public License, version 3 or later](LICENSE). See [optional mods](https://github.com/Tereseus/pan-source/blob/main/mods/README.md) for the data dividend.
