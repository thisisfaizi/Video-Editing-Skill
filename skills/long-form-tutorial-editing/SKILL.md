---
name: long-form-tutorial-editing
description: House style and complete pipeline for long-form YouTube tutorials and build logs recorded as screen + face cam (Cap projects, OBS or similar), 10-60 min, landscape 1920x1080 rendered at 4K60 with HyperFrames. Cuts still silences, turns long silent working stretches (an AI agent coding, typing a prompt, a browser extension filling forms) into time-lapses with a visible fast-forward badge, redraws the mouse pointer, keeps the speaker's camera mirrored, hides the camera where the voice was dubbed later, blurs private data, adds chapter slabs, tip chips, list cards and a soft original music bed, then writes English .srt subtitles and the YouTube upload copy. Use when the user asks to edit a multi-part tutorial or series episode ("Part N edit karo", "edit my raw recording", "make it like the previous parts"). For reels, shorts and talking-head clips use short-form-video-editing instead (and use it for the Short + Reel cut from the long video).
---

# Long-form tutorial editing (house style)

A screen-recorded tutorial lives or dies on pace and trust. The viewer must never wait through dead air, must always
know when time is being skipped, and must never see something private. Everything below exists because an earlier
episode got it wrong.

**Talk to the user** in simple English or Roman Urdu, addressing them as "ap". **"Edit karo" means deliver the finished
video** (render + subtitles + upload copy) in the same run; questions go in the final message, after the work.

## Order of work

1. **Read the previous episode's project first** (README, brief, upload copy, its work/ scripts). Copy its scripts as the
   starting point; continuity matters more than novelty. Past chats are usually gone: the project files are the memory.
2. **Inventory the raw recordings** (one or more Cap projects per episode, several segments each): duration, camera
   present, mic on or off, system audio. Note the order the user gives (e.g. 5a -> 5b -> 5c -> 5d).
3. **Voice:** use the recorder's enhanced voice export (Cap: export a hard-linked/APFS clone with system audio muted and
   the camera hidden), check it is 0 ms off the raw mic. A part dubbed later (mic was off) gets its voiceover file
   denoised (RNNoise `arnndn` + light `afftdn`), levelled region by region, and placed on that part's export clock.
4. **Merge** every part onto one source clock (`sources.py`): screen 60 fps CFR, camera 30 fps, voice, game/system audio.
   Each part's clock must equal the clock its transcript uses, so `S(part, t) = part_start + t`.
5. **Transcribe** each part (whisper large-v3-turbo, the spoken language). Expect hallucinated lines in silence
   (subtitle-credit phrases, "music", one phrase looped): drop them.
6. **Watch before cutting:** contact sheets every 10-20 s per part, plus a silence + screen-motion scan (`gaps.py`).
   Write down: talking stretches, what happens in each silent stretch, wrong claims, retakes, private data on screen.
7. **Secrets + privacy sweep** (always; see references/privacy.md). Decide every blur before conforming.
8. **Cut list** (`edl.py`, see references/pipeline.md): regions of kept talk, explicit time-lapses, hard cuts for
   retakes/wrong claims, automatic silence handling, the cold open.
9. **Conform** the body tracks to the cut list, then the **pointer + privacy pass** (`cursor.py`).
10. **Subtitles:** hand-translate the kept lines into English cues (delegate per part to parallel agents with the kept
    regions; they mark guesses with "?"). Fix any cue the screen contradicts. Never write out emails/phones/IDs.
11. **Build** the composition (`build.py` + `template.html`), **music bed** (`music.py` + `music_mix.py`), then
    `npm run check`, snapshots at every new element, the mirror check, the premium check.
12. **Render** 4K60 in pieces that fit the disk (`split_render.py N` + `render.sh N`), join, verify duration/fps/LUFS.
13. **Upload copy** (title options, description with chapters, tags, pinned comment, checklist) + English .srt.
14. **Short + Instagram Reel** from the body tracks with the short-form-video-editing skill.
15. Final message: what was done, the theme of any correction chips, and open questions (links to add, data left visible
    on purpose, claims you could not verify).

## House rules (never break)

1. **Camera always mirrored** (`scaleX: -1`) in every shot: bubble, full frame, punch-ins, held phones included.
2. **A dubbed part has no camera.** If the voice was recorded after the screen (mic was off), hide the face cam for that
   whole part: lips would not match. Keep only the voice.
3. **Dead air is removed.** Silent + still: cut to 0.3 s. Silent + moving for 5 s or more: time-lapse. Short moving
   pauses keep up to 1.5 s. Never tighten silence inside a time-lapse.
4. **Every speed-up is labelled.** A fast-forward badge (two triangles + "8×" + "SPEED-UP") is on screen for the whole
   sped-up stretch, with the real rate. Rates: 4× under 15 s, 8× under 45 s, 12× under 2 min, 16× beyond; prompt typing
   6-16×. Voice and app sound are muted in a lapse; the music carries it.
5. **Mouse pointer redrawn.** Cap's display track has no pointer: draw it back from cursor.json on every body frame and
   in the cold open, after any blur. An upload without the pointer was once pulled.
6. **No burned-in subtitles.** English .srt only, uploaded as captions.
7. **Voice at -14 LUFS**, peaks under -1.5 dBTP. App/game sound is a bed carved under the voice.
8. **Music: very little, original, copyright-free.** Synthesised in code. About -21 LUFS under time-lapses, near
   silent (-40 LUFS) under speech, nothing under the channel intro/outro; low-passed and dipped at 1-3 kHz.
9. **Wrong on camera = cut or corrected.** Cut a claim that is wrong and then corrected (e.g. "it's published... sorry,
   not yet"). A claim left in that is incomplete gets a correction chip ("The exact rule: testers stay opted in for 14
   days"). Verify facts against the relevant skill or docs before writing a chip.
10. **Nothing private on screen.** Other apps' names, account lists, emails, tester lists, keys, passwords, chat
    windows: pixelate (24 px blocks) for the whole time they are readable, or cut the stretch if nothing happens in it.
11. **Brand frame:** cold open (the most impressive 10-20 s, with a 3-line headline) -> channel intro -> body -> channel
    outro (end-screen slots). The outro is the last 20 s.
12. **Look:** the series' own look stays fixed across episodes (here: Anton + JetBrains Mono, one yellow accent on ink;
    screen in a rounded box, round face bubble bottom-right, full-frame camera for the talking-to-camera stretches with
    alternate 1.0/1.08 punch-ins on jump cuts, chapter slabs, tip chips, list cards, recording-time stickers).
13. **Ask before deleting** earlier episodes' masters or anything outside the project to free disk.
14. **Public repos and uploads:** never put private data in them; upload Private first, publish only on the user's word.

Details, numbers and code patterns: references/pipeline.md. Privacy and secrets: references/privacy.md. Every
correction the user has made: references/corrections-log.md (add to it after every episode).
