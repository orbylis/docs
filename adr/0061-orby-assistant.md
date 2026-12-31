# 61. Orby, a preinstalled assistant

Date: 2026-12-31

## Status

Accepted. The typed chat, system tools, Ask panel work, calendar, tasks, mail, voice and the agent backend are built.

## Context

Orbylis has local models, paired computers, coding agents, dictation and a tool and safety layer
(`orbylis-marble`), but no system-wide assistant.

## Decision

- `orbylis-orby` (Vala, GTK 4, Granite 9) is an RPM in the image, not a Flatpak: it needs the host's agents, D-Bus and
  audio.
- It uses Marble's models client, tool runner and policy. It gets no way around them.
- Super+Space opens it. Gala's keyboard-layout switching moves to Super+Alt+Space.
- Tools that change no data and are easy to reverse (volume, music, opening an app) run without a card, unless the turn
  holds outside text and they cannot be undone, or they would send private text away.
- When AI is off it is hidden and quits. Supervised accounts have no web search, which parental web filters would not
  cover.
- Its settings are a page of AI Settings, not a window of its own.
- Weather has one owner, `orbylis-weatherd` (`org.orbylis.Weather1`, package `orbylis-weather`, built from
  `orbylis-panel-datetime`). The panel indicator and Orby both read it, so they agree on the place, the source and the
  units. "Here" is the town chosen in Date & Time settings, otherwise where the computer is. It also sends the severe
  weather notifications.
- With an Ask panel open in the window the person was last in, Orby works with it (`org.orbylis.Marble.AskPanel1`, on
  the app's own bus name, from Marble). The app runs its tools under its own policy and shows its own cards. The panel
  answers only the owner of `org.orbylis.orby`, so a Flatpak app needs `--talk-name=org.orbylis.orby`. Its content is
  read only when a question is asked. Private content goes to models on the person's computers only; other app content
  reaches a cloud model only with "Share with cloud models" on.
- Calendar and tasks come from Evolution Data Server, as the panel and the Calendar app see them. Adding always asks.
- Mail is read by asking Mail (`org.orbylis.mail.Assistant1`, which D-Bus starts without a window). It searches every
  folder of every account but Junk and Trash, reads, and opens a filled-in composer. It cannot send, move or delete, and
  answers only the owner of `org.orbylis.orby`, and nobody while AI is off.
- A model that is not on the person's computers gets the mail, calendar and task tools only with "Share with cloud
  models" on. Encrypted mail is never given to it.
- Voice. Speech is turned into text by the desktop's dictation server (its client and the end-of-speech detector moved
  from Marquee into Marble). Orby speaks with Kokoro voices through sherpa-onnx, taking the sounds from `espeak-ng`, or
  with the system voice. "Hey Orby" is heard by `orbylis-orby-listen`, a user service that is enabled only while that is
  turned on; it stops listening while the screen is locked, the microphone is muted, words are being dictated or AI is
  off. Holding Super+Alt+V talks: gala grabs the key with its release, which a plain keybinding does not report.
- The speech models are downloaded when voice is set up, from the sherpa-onnx releases, with pinned checksums, as the
  dictation models are. They are not in the model mirror: that would mean publishing them first.
- A sandboxed app may talk to Orby so that Orby can use its Ask panel, but every voice call refuses sandboxed callers:
  otherwise such an app could turn the microphone on.
- Agents. A coding agent can answer instead of a model: `orbylis-agent --chat` runs it with no tools of its own, and it
  starts `orbylis-orby --mcp`, which passes its calls to the running Orby over a socket that exists only while a question
  is answered. So an agent's calls meet the same policy and cards as a model's, and what it read from outside still
  counts in later questions. The agent keeps the conversation in its own session files. It is treated as a model
  elsewhere (asked about once, not given personal data unless shared) unless it runs a model on this computer. Claude
  Code and Codex only. Codex keeps tools that only read MCP resources or ask the person a question, and still reads the
  person's `~/.codex/AGENTS.md`; neither lets it act.
- On the voice overlay a change that has to be allowed shows its card there; a suggestion to accept, and leaving the
  computer, are still answered in the window.
- Files. `files.search` in Marble's files pack, offered when the app's provider can search; Orby's asks the localsearch
  index. Search, reading and opening are held to the folders chosen in AI Settings; nothing renames, moves or trashes.
  Names and words from files are outside text. So opening a file after a search asks first.
- Timers and reminders are told by a separate user service, so they do not need Orby running. They also fire if AI has
  been turned off since: a reminder the person asked for is not dropped silently, and the service uses no AI.

## Consequences

- People with more than one keyboard layout switch with a different shortcut.
- Other apps that show weather should ask the service too.
- The first mail question after sign-in starts Mail in the background, which then also watches for new mail for a few
  minutes.
- A named place, or a question while the panel's weather is off, is fetched when it is asked and not kept.
