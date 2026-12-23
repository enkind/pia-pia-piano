# Decisions

## 001 — Synthesize sound in the widget, started by the user's first tap

**Date:** 2026-11-10
**Status:** Accepted
**Measured against:** Codex desktop (`/Applications/ChatGPT.app`) through
`@enkind/agent-playground` 0.1.1, `@modelcontextprotocol/ext-apps` 2.x; Cursor
read from its shipped bundle only

### Context

A piano that cannot make a sound is a picture of a piano, so whether an MCP App
may play audio at all decided whether this project exists. The MCP Apps spec
says nothing about audio: its resource `permissions` cover camera, microphone,
geolocation, and clipboard writes, and nothing else.

### What we measured

Neither host's sandbox stands in the way. Codex frames apps with
`sandbox="allow-scripts allow-same-origin"`, Cursor with `allow-scripts`, and
Web Audio needs neither more flags nor a permission.

Both gate audio behind a user gesture. Cursor's Electron runs with
`autoplayPolicy: "user-gesture-required"`. In Codex, an `AudioContext` created
when the widget loads reports `suspended`; after the first tap on a key,
`resume()` moves it to `running` and the note is heard. Two taps, two notes.

Fullscreen differs by host. Codex offers it when the app declares it: with
`availableDisplayModes: ["inline", "fullscreen"]` in the `App` capabilities,
the host reported both modes, showed its own "Open app in tab" control, and
answered `requestDisplayMode({ mode: "fullscreen" })` with `fullscreen`,
moving the widget into a tab beside the thread (`maxHeight: 772, maxWidth: 615`
there, against `maxWidth: 736` inline). Cursor reports only `inline` and
answers every display-mode request with `inline`.

### Decision

Play notes with a small Web Audio synthesizer in the widget: three sine
partials under a fast-attack, exponential-decay envelope. The bundle stays
self-contained, with no samples to inline or fetch. Never sound before the
user has tapped; the first tap resumes the context.

Declare fullscreen in the app's capabilities, and show a fullscreen control
only when the host lists it in `availableDisplayModes`. There is no rotation
to landscape: locking orientation needs the document's own fullscreen, which
a sandboxed frame does not get, so the keyboard fits the frame instead by
showing only the range a song uses.

### Consequences

The tone is recognisably a keyboard but not a piano. A song cannot start
playing by itself when the widget opens, which suits a wait-for-me piano where
the user plays every note.

### What would reopen this

- The synthesized tone proving too thin for people to enjoy, which would mean
  weighing a few compressed samples against bundle size.
- A host that blocks Web Audio even after a gesture.
- Cursor or a mobile host offering fullscreen, or a mobile host where the
  keyboard cannot fit in portrait.

### Amendment — 2026-11-24: iOS

After the directory listing went live, the piano was reported silent on
iPhone. Two WebKit rules the desktop hosts above don't have explain it.

- For a touch, `pointerdown` is not a user activation; only `pointerup` and
  `touchend` are. A context resumed only on key-down never starts, so keys
  also resume it on `pointerup`.
- Web Audio plays in the ambient audio session, which the silent switch
  mutes. While a media element plays, WebKit moves the page to the playback
  session instead.

Measured in the ChatGPT iPhone app, through probes shown in the widget in
1.0.6 and 1.0.7. The app frames the widget cross-origin in a web view.

- `navigator.audioSession.type = "playback"` reads back `auto`: WebKit drops
  it in a cross-origin frame without the `microphone` permission policy.
- With the silent switch on, the context reports `interrupted`.
- `<audio>` clips from `data:` and `blob:` URIs, 8-bit or 16-bit WAV, fail
  with `MEDIA_ERR_SRC_NOT_SUPPORTED` and a `media-src` CSP violation. The
  silent `data:` clip shipped in 1.0.4 therefore never played.
- An `<audio>` element whose `srcObject` is a
  `MediaStreamAudioDestinationNode` stream from the context plays. The
  context then reports `running`, and the piano sounds on the silent switch.

The first key press therefore starts such an element, with nothing connected
to the stream, and it plays for as long as the widget lives. The cost is
that, like any media playback on iOS, it pauses other audio, such as the
user's music.

The fix ships under the approved resource URI (`UI_VERSION` stays `5`), which
departs from the bump rule in `AGENTS.md`. A published listing may have frozen
the tool's `resourceUri`, and the server serves only the current one, so
bumping it could leave the piano with no widget at all. The cost is
measured: the ChatGPT iPhone app kept showing the 1.0.6 widget for about 25
minutes after 1.0.7 was deployed.

## 002 — The user is the clock: a melody of pitches, no durations

**Date:** 2026-11-10
**Status:** Accepted

### Context

A song on a keyboard can be taught three ways. Falling notes, as in rhythm
games, need tempo, durations, timing windows, and vertical room the inline
card does not have, and they punish a beginner for being slow. A play-along
that sounds the song at tempo needs durations from the agent and a transport.
A wait-for-me piano lights the next key and does nothing until it is pressed.

### Decision

Wait for the user. The tool takes `{ title, notes }`, each note a `pitch` in
scientific pitch notation with an optional `lyric` syllable. There are no
durations, rests, chords, or tempo, because none of them carries information
when the user sets the pace. A wrong key still sounds, flashes red, and leaves
the lit key where it is.

The keyboard shows the song's range widened to whole white keys and padded to
at least an octave. The server refuses a melody wider than three octaves, so
every key stays wide enough to hit in an inline card, and refuses any pitch it
cannot parse, both with a reason the agent can fix. `lib/song.ts` is the one
definition of a playable song, used by both the server and the widget.

The queue above the keyboard shows the melody's shape, not a row of labels:
each note is a dot set as high as its pitch, the sung syllable is the line you
read, and the note name is a small hint beneath it. Boxed note names read as
buttons sitting over the keys below them, and people playing along follow the
lit key and the words rather than the names.

The key after the lit one carries a faint wash of the same colour, and its dot
in the queue a faint one, so the hand can move before it has to. When the next
note repeats the lit one, the lit key shows a small dot instead. The hint fades
in 300ms after the lit key moves: arriving together, the two read as one
instruction, and the eye has to work out which is first. The lit key comes on
almost at once and a miss with no fade at all; reduced motion keeps the delay
and drops the fades.

Presses are judged inside a reducer against the state at the moment of each
press, not against the last render, so two keys pressed within one frame are
still scored in order.

### Consequences

Agents write less and get it wrong less: a melody is a list of note names.
The piano cannot teach rhythm, and a song whose identity is its rhythm will be
recognisable only to someone who already knows it.

### What would reopen this

- People asking to hear the song before playing it, which would bring back
  optional durations and a Listen button.
- Songs that need both hands, which would mean chords and a second lit colour.

## 003 — The skill and the tool each stand alone, and naming no song still opens a piano

**Date:** 2026-12-23
**Status:** Accepted
**Measured against:** the published 1.0.2 package in ChatGPT on the web, Free
plan; Codex CLI 0.180.0-alpha.5 with GPT-6 Luna at low effort; plugin analytics
through 2026-12-21

### Context

In its first month the directory listing had 34 installs. The skill was read
for 22 people, and `open_piano` was called for 16. The worry was that ordinary
ChatGPT users never get the skill, so the tool's own text has to carry them.

### What we measured

What the model sees before it decides to act differs by host:

- ChatGPT Free lists the plugin's skill with its `description`, and reads
  `SKILL.md` successfully. The tool description arrives with the tool. Asked to
  quote everything it could see, it showed no server `instructions`.
- Codex shows a plain MCP server as roughly the first 185 characters of its
  `instructions`, and the published plugin as its listing subtitle. The tool
  description is not visible until the model looks the tool up.

On ChatGPT Free, prompts that named a song opened a piano (3 of 3). Prompts
that named none, "open the piano" and "I want to play the piano", read the
skill and got a question back (2 of 2), because the skill said to ask. That
is consistent with the gap in the analytics, which count users and not prompts.

A modern pop song opened with a short invented melody and no warning, after a
web search that found no notes.

On a paid plan the same published plugin opened Twinkle Twinkle Little Star for
"open the piano", once each on GPT-6.2 Sol and GPT-6 Luna, so the question is not
what every ChatGPT user gets. Smaller models fail another way: they open a piano titled "Piano" holding a
single C4. Codex did that with the previous text in 3 of 3, and so did ChatGPT
with GPT-6 Luna on a private copy with the new skill and the previous tool text,
in 1 of 2. Neither of those runs showed the skill being read.

In Codex with the skill hidden, the subtitle alone led to a piano in 13 of 33
song requests, against 21 of 33 with the skill. The model read `SKILL.md` in
only 2 of those 33: its `description` does most of the work.

### Decision

- When no song is named, open the piano with a simple song and say the user can
  ask for another. Do not ask first.
- The tool description carries everything needed to use the piano well without
  the skill, and the skill says the same things at more length.
- `instructions` open with when to use the piano, since a host may show only
  their start.
- Exclusions (chords, other instruments, theory, buying advice) stay out of the
  text a host shows first: the opening of `instructions` and the skill's
  `description`. They sit later in the tool description and in the skill body.
- The tool result, read just before the reply, asks for a warning when a modern
  song's notes were not found.

Run side by side in Codex, this version opened a piano in 19 of 19 requests with
the skill and 19 of 19 without it, and in none of 12 about chords, guitar, or
buying a piano. All 20 that named no song got a real melody of 14 to 42 notes.
With the exclusions in the opening text and no skill, "open the piano" and "I want
to play the piano" opened one in 3 of 10.

The warning is weak. Asked for in the tool description it never appeared (0 of
6); in the result it appears about a third of the time (16 of 50). Widening it to
"modern or little-known" songs lost it altogether (0 of 6).

The listing subtitle, which is what Codex shows for the published plugin, is
unchanged: the one alternative tried did no better.

### Consequences

The same guidance lives in two places and has to be changed in both. The tool
text reaches published users once a scan of the live server passes OpenAI's
automated checks: daily, or within a minute from Rescan in the portal. The skill
needs a new package and a review.

After 1.0.10 and a rescan, the two prompts that had got a question on ChatGPT Free
each opened Twinkle Twinkle Little Star, once each, while the published skill
still said to ask. The tool text was enough to change the behavior.

Melodies are still written from memory, and small models still drop or invent
notes. Wording reduces that and does not fix it.

### What would reopen this

- Analytics after the release still showing people whose skill was read but who
  never got a piano.
- Wrong melodies being the main complaint, which would mean giving the agent
  real notes to work from rather than better advice.
