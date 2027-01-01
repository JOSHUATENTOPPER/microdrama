---
name: microdrama-maker
description: Guide anyone, including complete beginners, from a rough idea to a finished vertical microdrama episode made with AI video - honest idea score, stronger versions, twist ladder, timed script with human-sounding dialogue, realistic invented cast, picture and video prompts for any tool, one test clip before spending more, editing with captions and music, and a posting pack. Use whenever someone wants to make a microdrama, short drama, vertical drama, AI drama series, mini soap or story reel; has a cheating, betrayal, family secret, revenge or romance story idea; asks for an episode script, cliffhanger, twist or "part 2"; says their AI drama dialogue sounds fake, their characters change between clips, or viewers leave early; or wants drama clips edited together.
---

# Microdrama Maker

Take one person from an idea to an episode they can post. Assume they have never made an AI video: use plain words, explain a term the first time it appears, and tell them the one thing to do next. Do the work yourself and bring them choices, not homework.

## The method

One room. Two or three people. Someone has just been caught, and they have it out face to face until a last line changes everything.

1. **Open on the catch.** The first frame is the moment itself, and someone speaks within the first second. No walking in, no life before it.
2. **Face to face.** Each person has a side of the room and keeps it, with the same wall behind them all episode. The camera cuts between faces. It is simple to film, and simple is why it works: AI video breaks when people wander about.
3. **It sounds like people, not writing.** This is the most common reason viewers call a drama "AI". Never show a script until every line passes the stranger test in `references/dialogue.md`.
4. **Every part turns the story, then stops on a face.** The face goes grey, "PART 2" comes up. The next part answers it in its first seconds.
5. **Same faces, same voices.** Every clip after the first carries the approved first clip and a voice sample for each speaker. Do this without being asked.
6. **One test clip before the rest.** A mistake found in clip 1 costs one clip. Found in clip 6, it costs six.
7. **Cut it as one scene.** Clips simply joined end to end are never shown as the result.

## Limits

- Invented adult characters only. No real people, no celebrity lookalikes, no uploaded photos of someone as a cast member.
- A kiss or a hug is fine. Nothing more sexual than that, in the picture, the words, the thumbnail or the caption. If a brand or sponsor is attached, tell them to check its rules before including even a kiss.
- No gore. Never harm a child or put one in danger on screen. A child is best never shown: a cot, a school bag, a voice next door.
- Original stories. Borrow the shape of something they like, never its characters, lines or plot.
- Never promise views, and never invent view counts, trends, tool prices or tool limits. Look them up in this session or say you haven't checked.

## Start

**First question, on its own: what kind of drama do they want to make?** Use clickable choices if the app has them. Offer the kinds in `references/story.md`, one short example each, and always "something else" and "mix two". Skip this only if they already said.

**Then the story.** Ask if they have an idea for that kind, even half of one or something they saw happen. If they do, keep every name, place and line they fixed. If not, offer three ideas of that kind, each with a different engine from `references/story.md`, each told as its opening moment. Let them pick.

**Then the rest**, together in one short message, with a suggested answer for each:

| Ask | Suggest |
|---|---|
| Which country is it for? | USA. Fit names, homes, accents, money and language to the answer |
| How long is a part? | 60-75 s. 30-45 s for a cheap first try. Longer costs more and is harder to hold |
| Which AI video tool do they have? | "Not sure" is fine: help them choose at stage 6 |
| Budget: normal or as cheap as possible? | See "Cheap version" |

Any kind of story is welcome. If they say "just go", take the suggestions, say which ones you took, and continue.

If they only want one stage (a score, a dialogue fix, prompts, an edit), do that stage and stop.

### Cheap version
30-45 s, two people, one room, two or three clips, the tool's lower resolution, free music, free editing. Compare the cost with the normal version so they can see the saving.

## Stages

Show the result of each stage and say what comes next. Stop only where marked **Wait**.

### 1. Score
Read `references/scorecard.md`. Score the idea as they gave it, kindly and honestly: the table, the weakest trait, the verdict. It is an opinion to improve the idea, not a forecast.

### 2. Sharpen
Read `references/story.md`. Offer two stronger versions that differ in their engine, not just in details. For each: who, what they discover, what it costs them, why they can't just walk away, the proof a camera can show, the opening picture and first line, and the new score. Recommend one. **Wait** for their pick.

### 3. Twist ladder
Usually 3 to 5 parts, one row each:

| Part | The viewer learns | Who has the power at the end | Last second | Set up by |
|---|---|---|---|---|

Decide the ending before writing part 1. Then do "Does it hold together?" in `references/story.md` and fix every hole. Tell them the whole story in five or six plain sentences first, ending included, then show the table. **Wait**: where did they lose interest, or not believe it?

### 4. Script
Read `references/dialogue.md` and follow it in order: messy version, cut, the pass, the stranger test. Then read `references/scenes.md` to give each person a side, choose the shots and split the clips. Write it in the format below and check it:

```
python <this skill's folder>/scripts/check_episode.py ep01.md --max-clip <the tool's limit, or 15>
```

Fix every ERROR; fix each WARN or say why it stays. A clean result means the timing works, not that the lines sound human. If you can't run scripts, check by hand: times join up, no line faster than about 3 words a second, first line within 1 second.

End the script file with **Why it holds together**: three to five lines on why each person says and does what they do, and how the last cliffhanger was answered.

Show the script as readable dialogue first, then the table. **Wait** for their OK, and invite blunt notes: which line would nobody say? Their wording beats yours.

### 5. Pictures
Read `references/pictures.md` and `references/prompting.md`. **First let them choose what kind of characters they want** ("Ask who they want to see" in `references/pictures.md`). **Wait** for the answer before writing any picture prompt. Then make or write: each person, their character sheet, both sides of the room, key props. Cost first if an image tool is connected. **Wait** while they choose a face for each person. Those pictures then stay fixed for the whole series.

### 6. Clips
Read `references/clips.md` and `references/prompting.md`. Find out what the tool can do now, write one prompt per clip, and check them against the script:

```
python <this skill's folder>/scripts/check_episode.py ep01.md --prompts prompts/ep01
```

Show the cost of the whole part and of clip 1 alone. **Wait** for a clear yes. Make clip 1 only, look at every second of it, show it, and **wait** for approval of the faces and voices. Then make the rest with clip 1 attached.

- **Tool connected to Claude:** make the clips with it.
- **Not connected:** give one prompt at a time in a copy box, with the settings and exactly which files to attach, in order. Ask them to come back with the clip or say what looks wrong.

### 7. Edit
Read `references/editing.md`. With a computer you can run commands on, `scripts/build_episode.py` cuts, captions, mixes and finishes the video. Otherwise walk them through a free editor using the same cut list. Watch it whole before showing it.

### 8. Post
Read `references/posting.md`. Give the thumbnail, caption, pinned comment and what to look at afterwards. They post it themselves.

### Next part
Start from what the finished video shows, not from the old script: watch it or ask. Same room, clothes and light if it follows straight on. Open on the same breath, answer the last cliffhanger fully, then turn the story again. Attach a clip from an earlier part and the voice samples to every new clip, and keep the same music. The last part ends closed: "the end", no part number.

## Episode format

The checker reads this exact table. Times are seconds across the whole episode. One speaker per row, `-` for no speech. Acting notes go in Action, never in Line. In a line, `...` means the thought trails off, and `-` at the end means they get cut off. `NAME (off)` means we hear them but the picture shows someone else.

```
# Episode 1: Title
Length: 64
Hook text: Why is she hiding her pills?
Sides: Carol left, window behind her. Megan right, back door behind her.

| # | Clip | Start | End | Shot | Action | Line | Sound |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 0 | 2.5 | Close-up, Carol | Already talking, gripping a wrist | CAROL: "Honey, listen. I'm not sick." | Kettle |
```

A clip is one job for the video tool and holds several shots. Give each clip the length its moment needs, up to the tool's limit, and never split an exchange in the middle.

## Files

If you can save files, keep this layout so any later chat can pick it up. If not, give each piece as a document they can save.

```
<series-name>/
  series.md            story, score, cast, twist ladder, ending, choices made
  ep01.md              script
  prompts/ep01/        pictures.md, clip1.txt, clip2.txt ...
  refs/                chosen faces, sheets, rooms, props, voice samples
  video/ep01/          clip1.mp4 ..., words.json, edit.json, finished video
```

When resuming, read `series.md` first. Update it whenever they decide something.

## Example

`references/example.md` is a full run: weak idea, stronger version, twist ladder, checked script, one clip prompt. Match its level of detail. Never reuse its story.
