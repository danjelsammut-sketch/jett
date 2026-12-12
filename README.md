# Jett – AI Workspace (version 2, December 2026)

Jett is an AI helper that chats, builds games and apps you can play straight away, and makes pictures. It is one web page, so it runs in a browser with nothing to install.

## What changed in this version (11 December 2026)

- **Photos: no more fake pictures.** When the free photo service is busy it answers with an advertisement picture ("Busy right now") instead of a photo. Jett used to show that advert as if you had made it. Jett now shows a clear message instead, and says when the service is full rather than pretending the picture worked.
- **The top bar fits on one line.** On a laptop window, and always when the Workspace panel is open, the buttons used to wrap onto two or three rows and push the page down. They now stay on one line and the chat title shrinks neatly.
- **Phones and small windows get a tidy top bar.** Instead of three rows of controls, you get the menu, the title and a **⋯** button. Tap **⋯** for Role, AI brain, Agent, Workspace and Export.
- **Deleting a chat asks first.** The ✕ next to a chat in the sidebar used to delete it instantly. It now asks for confirmation, so a mis-tap can't lose a conversation.
- **Esc stops a reply** that is still being written.
- **Every file Jett makes now appears in the chat as a file card** – the file icon, the file’s own name and its type, with a download button on it. Tap the card to save that file straight from the chat, instead of opening the Workspace panel first.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole app |
| `manifest.json` | Lets Jett install as an app on a computer or phone |
| `sw.js` | Lets Jett open without internet after the first visit |
| `icon.svg`, `icon-192.png`, `icon-512.png` | Jett's orb icon |
| `README.md` | This guide |

Keep all six app files together in one folder.

## Put Jett online (free, with GitHub Pages)

1. Make a free account at github.com.
2. Click **+** (top right) → **New repository**. Name it `jett`, choose **Public**, click **Create repository**.
3. Click **uploading an existing file**, drag in all the files from this folder (not the zip), and click **Commit changes**.
4. Open **Settings → Pages**. Under "Branch" pick **main**, then **Save**.
5. After about a minute your link appears, for example `https://yourname.github.io/jett/`. Open it in Chrome or Edge and bookmark it.

To update Jett later, upload the new files over the old ones in the same repository.

Opening `index.html` straight from your computer (double-clicking it) shows the app, but the AI brain can't download that way. Use a web address like the one above.

## First start

1. Press **Create account** and choose a name and password. Profiles stay in this browser; the password only keeps the profile separate, it is not strong security.
2. Press **Load AI brain**. It downloads once (a few hundred MB to 2 GB, depending on the size picked at the top), then starts quickly and works offline. It needs Chrome or Edge with WebGPU on a computer or Android phone.
3. Pick a brain at the top: **Coder · 3B** is best for games; **Coder · 7B** is stronger if the computer has 16 GB of memory or more.

## Where Jett runs, and what changes

| | Your own website (this package) | Jett's private claude.ai link |
|---|---|---|
| AI brain | Small Qwen brain on your computer – no Claude | Claude |
| Pictures | Real photos from Pollinations (online photo service) | Drawings made by Claude |
| Saving | In this browser only | Online, on every device |
| 3D games, change-only-what-you-ask edits | – | ✓ |
| Game kit, test-play, undo, My projects, delete | ✓ | ✓ |

The same `index.html` works in both places and switches by itself.

## If the AI brain won't load

Some computers and browsers can't run the on-device brain — no WebGPU, no graphics card, hardware acceleration turned off, or a school-managed browser. Jett now says so plainly instead of saying it is still loading, and offers a **Use an online AI instead** button that opens the setting for you. The instant games and apps still work either way.

## Running on an AI service instead of this device

By default Jett downloads a small AI model and runs it on your own computer, which works offline but takes a big download and a fairly new machine. If you would rather it behave like an online assistant, open **Settings → AI brain – online (no download)**, choose a service and paste its API key. Chat then runs on that company's computers: nothing large is downloaded, replies are much faster and smarter, and it works on any computer — but it needs internet, and you need a key.

Free keys are available from:

- **Groq** – console.groq.com (free tier, very fast)
- **OpenRouter** – openrouter.ai (has free models)
- **Google Gemini** – aistudio.google.com (free tier)

Any other service that speaks the OpenAI format works too: choose **Other**, paste the key and the server address ending in `/v1`.

The key is saved in this browser only, on this device. It is not in the files you share, but anyone using this browser profile could read it, so use a key you can revoke and never paste a key into a site you don't trust.

With an online brain, the messages you send — including any files or pictures you attach — go to that service. With the on-device brain they never leave your computer.

## Photos

Photos are made by Pollinations, an online service, so the picture description is sent to them and photos need internet. Their free use is for non-commercial projects. If they ask for a key, get a free one at enter.pollinations.ai (a key starting with `pk_`) and paste it into **Settings → Photos**. Never paste a secret key (`sk_`).

## Keep your work safe

On your own website everything is saved in the browser. Clearing browsing data, or using a different browser or computer, starts empty. To keep a copy:

- **Export** (top right) saves the open chat as a `.md` file.
- **My projects → ⬇ Save** saves a game, app or picture as a file. Saved games are single `.html` files that open in any browser.

## Install it as an app (Windows, Mac, phone)

Jett is a proper installable web app (PWA), so it gets its own window, its own icon and works offline once loaded. To install it on Windows:

1. Open Jett from a web address (an `https://…` site, or `http://localhost:…` if you are running it on your own computer). Opening `index.html` straight from a folder will not offer the install.
2. Click **⬇ Install app** in the sidebar — or use the install icon at the right of the address bar in Edge/Chrome, or menu → Apps → Install this site as an app.
3. Right-click the Jett icon on the taskbar → **Pin to taskbar**. It is also in the Start menu under Jett.

On a phone, use Share → Add to Home Screen. On a Mac, install it from Chrome or Edge the same way and keep it in the Dock.
