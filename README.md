# Hi, I'm Tost

I live in Turin, Italy. I write software for two things: studying with less friction, and getting more out of AI coding agents on the subscriptions I already pay for.

## cli-funnel

[cli-funnel](https://github.com/SuperTost100/cli-funnel) lets you call Claude Code, Codex, Cursor Agent and Antigravity like an API. Each CLI has its own flags, event format, login and model list. cli-funnel turns them into one call, one event stream and one result shape, and your runs count against the subscription you already have instead of an API bill. The same call also reaches the Anthropic, OpenAI and Gemini APIs with a key, and local models through Ollama. It runs an OpenAI-compatible server, so any OpenAI SDK can use it, and ships React components for picking a model and signing in.

## Tost Work

[Tost Work](https://github.com/SuperTost100/tost-work) is a desktop app for doing everyday work with AI on your own files. Pick a project folder and say what you need. It runs Codex or Claude Code on your ChatGPT or Claude subscription, or with an API key, asks when it isn't sure, and shows you every file it changed. Skills teach it how you work, and jobs run a request on a schedule. It runs on Mac, Windows and Linux, and it's in alpha: 0.1.0-alpha is the first release, and the versions ending in `-dev` are test builds.

## Politost

Interactive textbooks and study tools for students.

- [Pyxis](https://github.com/SuperTost100/politost-pyxis): a desktop study tutor. Import your course material and an exam date, and it builds a plan with cited lessons, quizzes and flashcards. No account, no server.
- [Smartbook](https://github.com/SuperTost100/politost-smartbook): a web reader for smartbooks, textbooks with numbered formulas, worked exercises, a Python lab and graphs.
- [politost-content](https://github.com/SuperTost100/politost-content): the smartbook format. The spec, the parser and validator, and the CLI that packs a book into a `.ptsb` file.
- [politost-books](https://github.com/SuperTost100/politost-books): the free smartbooks the reader opens. Write or fix a book with a pull request, and the merge publishes it to [books.politost.it](https://books.politost.it).
- [Smart Builder](https://github.com/SuperTost100/politost-smartbook-builder): turns lecture notes, textbooks and past exams into a smartbook, using the AI command-line tools you already pay for.

## Tools

- [Rosettost](https://github.com/SuperTost100/rosettost): turns Windows apps into native Apple Silicon Mac apps ahead of time, with no emulator, virtual machine or Wine. PuTTY, Notepad++ and command-line tools like curl, ripgrep and Python already run.
- [Strillo](https://github.com/SuperTost100/strillo): a Mac notes app that keeps your notes on screen and, when one is due, covers every display while a furious sergeant reads it aloud. Add a note by saying one sentence, in English or Italian.
- [IWantAds](https://github.com/SuperTost100/IWantAds): a mod for Zen and other Firefox-based browsers that switches your ad blockers and privacy extensions off with one click, or on the sites you list.
- [areadidattica](https://github.com/SuperTost100/areadidattica-cli): your PoliTO course avvisi, messages, deadlines, course files, timetable, exams and grades as JSON on your own computer, through a command for agents and scripts and a small local API.
