# Hi, I'm Mark Koellmann

**Software support, enablement and product building · New York City · English and German**

At Iron Mountain I supported and trained sellers in five regions on the software they use every day. Now I build my own: a job-search app, tools for live streamers, and a game played by Twitch chat. I design the products, direct AI coding agents, and check what they make before it ships. I also stream and take photos.

I am looking for a full-time role in technical support, sales enablement, software training, or implementation. [See my portfolio](https://dev.deutschmark.online).

## Projects

<table>
<tr><td align="center" width="56"><img src="assets/icons/pathos.svg" width="44" alt=""></td><td><a href="https://yourpathos.app"><b>Pathos</b></a><br>Find roles on its own job board, tailor your resume from your real experience, and track every application.</td></tr>
<tr><td align="center" width="56"><img src="assets/icons/pathos-chrome.svg" width="44" alt="Chrome with Pathos badge"></td><td><a href="https://chromewebstore.google.com/detail/ecniiinpnbhcjicagdhipdogcajohdip"><b>Pathos Chrome extension</b></a><br>Fill job applications with your details, attach a reviewed resume, and draft answers from your experience. You review and submit.</td></tr>
<tr><td align="center" width="56"><img src="https://deutschmark.online/brand/icons/pixel/meteor-defense-32.png" width="44" alt=""></td><td><a href="https://meteors.deutschmark.online"><b>Chat vs. Meteors</b></a><br>A game your viewers play by typing. Type the words on falling meteors to launch missiles and defend Earth together.</td></tr>
<tr><td align="center" width="56"><img src="assets/icons/streamer-online.png" width="44" alt=""></td><td><a href="https://streamer.deutschmark.online"><b>Streamer Online</b></a><br>Design your livestream in one dashboard, with custom scenes, live chat, alerts, music, and interactive tools for your viewers.</td></tr>
<tr><td align="center" width="56"><img src="assets/icons/forgetmenot.png" width="32" alt=""></td><td><a href="https://github.com/koellmann/forgetmenot"><b>ForgetMeNot</b></a><br>A Twitch chat bot that remembers your regulars and their running jokes. Its memory stays on your computer.</td></tr>
<tr><td align="center" width="56"><img src="assets/icons/auto-iphone-uploader.svg" width="39" alt=""></td><td><a href="https://github.com/koellmann/auto-iphone-uploader"><b>Auto iPhone Uploader</b></a><br>Write a video's title and captions once on your PC, then post it from the real apps on your iPhone.</td></tr>
<tr><td align="center" width="56"><img src="assets/icons/alert-alert.svg" width="39" alt=""></td><td><a href="https://github.com/koellmann/alert-alert"><b>Alert! Alert!</b></a><br>Turn a video link or a file on your computer into a trimmed, cropped stream alert. Works with YouTube, TikTok, Instagram, and Facebook.</td></tr>
<tr><td align="center" width="56"><img src="assets/icons/chatnesia.svg" width="44" alt=""></td><td><a href="https://chatnesia.deutschmark.online"><b>Chatnesia</b></a><br>A memory game for Twitch communities. Guess who wrote real chat messages, with a shared daily game and live chat voting.</td></tr>
<tr><td align="center" width="56"><img src="assets/icons/markskill.svg" width="44" alt=""></td><td><a href="https://github.com/koellmann/markskill"><b>Markskill</b></a><br>Reusable instructions for AI coding agents, covering code review, interface design, and checking the work before shipping.</td></tr>
<tr><td align="center" width="88"><img src="assets/icons/training-wheels.png" width="62" alt=""></td><td><a href="https://github.com/koellmann/training-wheels"><b>Training Wheels</b></a><br>Teach an AI agent a real task the way you teach a kid to ride a bike, with you alongside and the wheels coming off one at a time.</td></tr>
<tr><td align="center" width="56"><img src="assets/icons/trainbar.png" width="44" alt=""></td><td><a href="https://github.com/koellmann/trainbar"><b>Trainbar</b></a><br>See when the next NYC subway train arrives, right on your Windows taskbar. Four themes, a station search, and a standalone .exe.</td></tr>
</table>

## Build notes

The problem, the choice I made, and what still needs work.

- [Keeping AI resume edits tied to real experience](https://github.com/koellmann/engineering-notes/tree/main/how-i-built-pathos)<br>How Pathos checks each edit against the person's own record, and the job board failure my alarm missed.
- [Running an assistant and an AI company from one PC](https://github.com/koellmann/engineering-notes/tree/main/ai-stack)<br>How I give work to AI agents, test it, and have a model from another company review it.
- [Making a chat game work over stream delay](https://github.com/koellmann/engineering-notes/tree/main/chat-vs-meteors)<br>The timing decisions behind Chat vs. Meteors.
- [Why my video uploader uses an iPhone](https://github.com/koellmann/engineering-notes/tree/main/4k60-native-ingest)<br>What changed after I checked the posted videos.
- [Giving an old iPhone a job on my desk](https://github.com/koellmann/engineering-notes/tree/main/iphone-desk-phone)<br>How I got an iPhone 5s talking to my PC.
- [Keeping stream overlays in sync](https://github.com/koellmann/engineering-notes/tree/main/scaling-streamer-online)<br>How Streamer Online shares updates across browser sources.
- [Giving a Twitch bot useful memory](https://github.com/koellmann/engineering-notes/tree/main/chat-bot-memory)<br>What ForgetMeNot keeps and how it picks context.

## Stack

- **Applications:** TypeScript, JavaScript, React, Vite, Zustand, Chrome Manifest V3
- **Data and infrastructure:** PostgreSQL, Supabase, Cloudflare Pages and Workers, Stripe
- **Media and automation:** Python, C#, FFmpeg, OpenAI API, Gemini, Twitch EventSub and Helix, Streamer.bot

## Links

[Portfolio](https://dev.deutschmark.online) · [Website](https://deutschmark.online) · [Build notes](https://github.com/koellmann/engineering-notes) · [Twitch](https://twitch.tv/thedeutschmark) · [Discord](https://discord.com/invite/hQEQE9myXX)
