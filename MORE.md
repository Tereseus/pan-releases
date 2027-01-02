# More about ΠAN

The short version is the [front page](README.md).

## Step by step

1. On the computer that stays on, open Setup and press Install. It opens one page in your browser.
   - Windows: `PAN-Setup.cmd`. If Windows warns you: More info, Run anyway.
   - Linux: `bash pan-setup.sh` in a terminal.
2. Setup opens the page Set up my phone. Point your phone's camera at the first code. Say yes to the download and to Install.
3. Open ΠAN on the phone, tap Scan the code, and point it at the second code.
4. Tap Turn it on, with your fingerprint.

Not sure about a step? Show this page to an AI and tell it where you are. Or let it do the installation: [the page for it](INSTALL-WITH-AI.md).

## More computers

- Run the same Setup there and pick "Add this computer to my ΠAN" at the top.
- On the phone: Settings, Your devices, Add a computer. Scan the code, and say yes when both show the same six digits.
- Then ΠAN can show and use that computer's screen on your phone, and open apps and pages there. Your AI can run commands and long jobs on it, find a file there and copy it to the computer you're at.
- Not while its screen is locked, and not in windows that run as an administrator.
- On Linux only on an X11 desktop, not Wayland. A Mac cannot be added yet.

## What needs your fingerprint

- An app gets in with your fingerprint, once.
- With the first app you let in, one yes also lets your AIs find your files, send them from one of your devices to another, and ask each other things. It counts while you are home and lasts until you turn it off.
- The first time an app wants to run commands on your computers, or to have another AI change something, your phone asks. That yes counts for 8 hours while you are home.
- A computer or an extra phone you only use from afar can be made a remote device, once: its screen then opens from your own devices without a question, and your AIs work on that computer, also when you are away and with administrator rights where ΠAN has them. ΠAN still asks when it sees deleting, installing, replacing a file or a safety setting in a command; a script can do all of it. And the hub computer always asks. A device of another person, a child's too, can never be one.
- Each time: buying, posting, and any command where ΠAN sees deleting, installing, replacing a file or a safety setting. A script does what is written in it, so let an AI work only where you would let it write one.
- Places where keys and passwords are kept are left out. ΠAN knows the usual ones by name, not every one there is.
- On the computer ΠAN itself runs on, every command asks: your memory is on it.
- The question says first in plain words what happens, then what the app says it is for, then the exact command. It stays on your phone until you say yes or no, until the app takes it back, or until it is too old to make sense.
- Settings shows what is open now, and ends it.

## Phone access

- With it ΠAN can use the apps on your phone for you, move a call out of the way and show your phone on another screen.
- Android allows this only to programs started through its developer tools. ΠAN starts its own small helper that way, the same way the app Shizuku does. You do not need Shizuku, and ΠAN does not use it.
- Your computer starts it over your home Wi-Fi: the phone asks you once to turn on Wireless debugging and to pair, or you plug the phone into the computer.
- After a restart of the phone it is off until the phone is on your home Wi-Fi again. Then it comes back by itself.
- Without it memory, listening, photos and timers work the same.
- To stop it: Settings, Screen control, "Pause phone control". It stays stopped until you resume. Bank and money apps stay locked either way.

## Languages

- Your talks through your AI app, translating and practising a language work in other languages too.
- ΠAN's own voice hears and answers English only, for now.

## A phone or not

- The phone needs Android 12 or later and a 64-bit ARM processor.
- Without a phone, the AI apps on your computers save notes, and read the memory if you say so in Setup. What needs a fingerprint does not work.

## Optional

- Your own smart model: ΠAN hands it the hard questions. Your own local model, with Ollama on any of your computers, and nothing leaves your home. Or link Claude or another model you already pay for.
- Tailscale, if you use it already. Nobody needs it.

## A public address

- Your own local model never needs one. It runs at home, like ΠAN.
- A cloud AI like ChatGPT or Claude runs on its maker's computers. To call ΠAN directly, those need an address on the internet that leads to your computer.
- Without one it still works. ChatGPT reaches ΠAN through its app on your computer. In a voice call with Claude, ΠAN's app on your phone passes the questions and the answers on.
- Get one if you can. With one the answers come faster, a call uses ΠAN directly, and Claude's website can use ΠAN too. Without one is the slower way.
- It has to be your own address, with a certificate. Tailscale Funnel is one way to get it. ΠAN gives you none, and nothing of ours stands in between. Each app still needs your fingerprint before it gets in.

## What leaves your home

- Your talks, your memory and your photos stay on your computer. Your phone and your other computers reach it over their own encrypted link. No company in the middle keeps anything.
- An AI app you connect reads what you allow, your memory too. With ChatGPT or Claude that goes to its maker. With your own local model it stays at home. You see who asked for what on ΠAN's page on your computer, and can turn an app off there or in the ΠAN app.
- A plain question for a fresh fact, like the weather, with no name on it.
- The hard questions, if you linked a smart model in the cloud. With your own local model they stay at home. Email addresses, phone numbers, card and ID numbers, street addresses and map positions are swapped out first.
- To know which apps are money apps, your phone asks Google's Play Store page about an app it does not know, about once a month for each app. Google sees the app's ID and your internet address.
- Bank, payment and crypto apps are locked for good. ΠAN never opens or reads them, and there is no switch for this.

## What it does not protect you from

- A phone or computer of yours in the wrong hands, unlocked. It can read your memory. One that reads far more than usual is stopped until you give your fingerprint, and a copy of everything needs it each time ([how it works](https://github.com/Tereseus/pan-source/blob/main/docs/READING-BRAKE.md)). Lock your devices. Lost one? Take it out on the pairing page on your computer: from then on it gets nothing more.
- Somebody at the computer itself. The memory is encrypted, but the key is on the same computer. Turn on that computer's own disk encryption, and keep strangers and bad programs off it.
- What you hand to others. A cloud AI like ChatGPT or Claude gets what it reads, and its maker's rules count from there. Your own local model hands nothing on.
- Other people's rights. A new ΠAN keeps what everyone says at home, and elsewhere only you and people you saved. Whether you may record others depends on where you are, and that is up to you.
