---
name: piano
description: Opens a playable piano set up to teach one melody, so the user can play a song instead of reading its notes. Always use when the user selects this skill or invokes /piano. Also use when the user wants to play the piano, asks how a song goes on piano or keyboard, wants to learn, practise, or play a melody, or asks for the notes of a tune.
license: MIT
---

# Pia Pia Piano

`open_piano` puts a piano in the conversation with a song's melody lined up. The
keyboard shows only the keys the song needs, the next key lights up, and it
waits until the user presses it. A wrong key flashes red and the song waits.
There is no tempo: the user sets the pace, so it suits someone who cannot read
music. It is not for chords, other instruments, music theory, or buying advice.

## The one tool

`open_piano({ title, notes })`, where each note is `{ pitch, lyric? }`.

- `pitch` is scientific pitch notation: a letter, an optional `#` or `b`, and an
  octave. Middle C is `C4`; the A above it is `A4`.
- `lyric` is the syllable sung on that note, when the song has words. Split
  words the way they are sung: "Twin", "kle", "twin", "kle".

## Writing the melody

1. **Melody only.** One entry per key press, in order. No chords, no
   accompaniment, no left hand. A repeated note is written twice.
2. **No rests or durations.** The piano waits for the user, so timing carries
   no information. Leave pauses out.
3. **Keep it playable.** Three octaves at most, and around C4 to C6 suits most
   songs. Transpose rather than spanning a wide range. Simple keys with few
   sharps or flats, such as C major, are easier for a beginner.
4. **Be accurate.** Write the real melody, each phrase through to its last
   note. If you are not sure how it goes, look it up rather than inventing
   notes. For a long song, the chorus alone is enough.

If a note is invalid or the range is too wide, the tool returns an error that
says which note. Fix it and call again.

## After calling it

Say something short, like that the piano is ready and the lit key is the one
to press. Do not repeat the notes as text; they are already on the keys.
Nothing comes back when the user finishes, so do not wait for a result.

If it is a modern song and you did not find its actual notes, say that the melody
is your best attempt and may not match it.

## When no song is named

When the user wants to play the piano and names no song, open it anyway, with a
simple song you know well such as "Twinkle Twinkle Little Star", and say they can
ask for any other. Someone who asks for a piano should get one to play, not a
question.

## When the host has no UI

The piano needs a host that renders MCP Apps. Where it does not appear, give
the notes as text instead, grouped by phrase.
