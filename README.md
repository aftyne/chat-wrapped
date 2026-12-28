# Chat Wrapped

Spotify Wrapped, but for a WhatsApp chat with one person.

Drop in a WhatsApp export and get a 16-card story about the two of you: who texts first, who replies faster, which phrases only you two use, and the longest you've gone without talking. Any card can be shared as a story-sized image.

Your chat is processed in your browser and is never uploaded.

**[Try the live demo](https://chat-wrapped-citamo.vercel.app)**. Tap **Try Sample** to see it with a fictional chat.

| Upload | Shared lore | Interest meter | Timeline |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/upload.png" width="200" alt="Upload screen with options to add a chat file or try the sample"> | <img src="docs/screenshots/shared-lore.png" width="200" alt="Shared lore card listing phrases both people use"> | <img src="docs/screenshots/interest-meter.png" width="200" alt="Interest meter card with a score for each person"> | <img src="docs/screenshots/timeline.png" width="200" alt="Timeline card charting message volume by month"> |

## Features

- **16 story cards** covering first messages, reply speed, top words, deleted texts, silences and more
- **Direct WhatsApp import** of `.zip` or `.txt` exports from iOS and Android
- **Perspective swap** to see the same chat from the other person's side
- **Image export** of any card as a 1260 × 2238 px PNG, through the device's share menu or as a download
- **Phrase lookup** that opens real messages behind each shared phrase
- **Keyboard navigation** with `←`, `→` and `Esc`

<details>
<summary>All 16 cards</summary>

| # | Card | What it shows |
| ---: | --- | --- |
| 1 | Origin Story | The first message and the reply to it |
| 2 | Total Volume | Message count, split per person, peak hour and day |
| 3 | Reply Speed | Median and average reply time |
| 4 | Who Cares More? | Who restarts the chat after 5 or more quiet hours |
| 5 | Deleted Texts | How many messages each person deleted |
| 6 | Top Words | Each person's most used words, without filler words |
| 7 | Shared Lore | Phrases and words you both use |
| 8 | The Yap Award | The longest single message |
| 9 | Left On Read | Times someone had to text again after 12 or more hours |
| 10 | Interest Score | A score built from reply speed, initiation, effort and double texts |
| 11 | Attachment Style | A playful texting-style label for each person |
| 12 | Red Flags | Five habits checked against the chat |
| 13 | Blocked You?! | The longest silence and who broke it |
| 14 | Subtext Decoder | What their short replies "really" mean |
| 15 | The Timeline | Message volume over time, with peaks and dry spells |
| 16 | The Move | A final grade and suggested next steps |

</details>

## How it works

```mermaid
flowchart LR
    A[".zip or .txt export"] --> B["Extract<br/>file-extractor.ts"]
    subgraph W["Web Worker"]
        B --> C["Parse<br/>parser.ts"]
        C --> D["Analyze<br/>analyzer.ts"]
    end
    D --> E["16 story cards"]
    E --> F["PNG export"]
```

**The heavy work stays off the main thread.** The page hands the file to a Web Worker, which unzips, parses and analyzes it, so the interface stays responsive on large chats. The worker keeps the parsed messages in memory, so swapping perspective skips the unzip and parse steps.

**Only the chat log is unzipped.** Photos, voice notes and other media in the archive are filtered out before decompression.

**The parser handles real export formats.** It reads both the iOS and Android layouts, detects day-first, month-first or year-first dates, supports 12- and 24-hour times, and joins multi-line messages.

**Most statistics come from a single pass over the messages.** To find shared phrases without storing every word pair, the analyzer uses a fixed-size hash table of 262,144 slots and only starts counting a pair the second time it appears. Each phrase keeps at most three message positions as examples.

**Exports have their own layout.** Instead of capturing the screen, the app renders the card in an off-screen 9:16 frame at 3× resolution. The image looks the same on every device and leaves out the navigation buttons.

## Privacy

There is no backend, database or analytics in this project. Your messages stay in the browser's memory and are gone when you close the tab.

Fonts are bundled with the site at build time, so the page makes no requests to third parties.

Exported cards can contain names and real messages, so check an image before you share it.

## Use your own chat

1. Open the chat in WhatsApp.
   - **iPhone:** tap the person's name, then **Export Chat**.
   - **Android:** tap **⋮**, then **More** and **Export chat**.
2. Choose **Without Media**.
3. Add the `.zip` or `.txt` file to [Chat Wrapped](https://chat-wrapped-citamo.vercel.app).

## Run it locally

You need [Node.js](https://nodejs.org) 20.9 or newer. There are no environment variables to set.

```bash
git clone https://github.com/aftyne/chat-wrapped.git
cd chat-wrapped
npm install
npm run dev
```

Then open <http://localhost:3000>.

For a production build, run `npm run build` and then `npm start`. To check the code, run `npm run lint`.

## Tech stack

| Area | Tools |
| --- | --- |
| App | Next.js 15 (App Router), React 19, TypeScript |
| Styling and motion | Tailwind CSS, Framer Motion, Lucide icons |
| File processing | Web Workers, fflate |
| Image export | html-to-image, Web Share API |
| Hosting | Vercel |

## Project structure

```text
app/                      Page, layout and global styles
components/
  cards/                  The 16 story cards
  story-container.tsx     Navigation, perspective swap and export
  export-card-frame.tsx   9:16 frame used for exported images
  upload-zone.tsx         File picker and export guide
lib/
  file-extractor.ts       Finds and reads the chat log in an export
  parser.ts               Turns the raw text into messages
  analyzer.ts             Computes the data behind every card
  sample-chat.ts          The fictional demo chat
workers/
  analyzer.worker.ts      Runs the pipeline off the main thread
```

## Limitations

- **It's made for two people.** In a group chat, only the two most active senders are analyzed.
- **The scores are for fun.** Interest, attachment style, compatibility and similar results come from simple rules, not psychology. Some lines are jokes with made-up numbers, and a few cards show placeholder values when a chat has too little data.

## Credits

Designed and built by [aftyne](https://github.com/aftyne).

Chat Wrapped is an independent project and is not affiliated with WhatsApp or Spotify.
