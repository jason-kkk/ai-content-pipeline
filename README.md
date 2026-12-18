# AI Content Pipeline — a vintage lighting channel run end to end with AI

An operating system for one person to run a specialist content channel across seven platforms in three languages, where AI does the volume work and a human keeps the facts and the taste.

The home platform is Xiaohongshu, where the account 开一下灯（hmf）— roughly "Turn the Light On" — has 1,602 followers and 138 videos, 136 of them public. Everything else is distribution: Instagram and YouTube and Pinterest as @having_morefun, Threads, Douyin and Weibo. The subject is vintage and designer lighting, which sounds narrow until you try it. Every lamp needs its maker, designer and year verified, its materials and voltage stated correctly, and a video that shows the moment it lights up. Get a year wrong and the collectors who follow this kind of account notice immediately.

A note on what this repository is and isn't. I don't write production code. I specify the workflow, build it with AI tools, run it on real content, and fix it when it breaks in public. What follows is the system as it actually operates, including the failures that shaped it.

## How a lamp becomes seven posts

The pipeline starts with a real object and real footage. I shoot the lamp myself, because the account sells trust in the object, and synthetic product video would spend that trust. From there AI takes the repetitive work, in a fixed order that matters more than it sounds.

First comes research and verification, before any copy exists. The model gathers what it can find about the piece — maker, designer, year, materials, comparable examples — and I check the claims against sources and against the object in front of me. Only verified facts move forward. Then AI drafts the Chinese product copy from those facts, adapts it rather than translates it for each platform, and prepares the video: transcoding to 1080×1920 H.264, pulling frame zero as the cover, running the pre-publish checks below. Distribution follows standing rules per platform, so a normal publish needs no fresh decisions from me. Afterwards the pipeline reads back what actually posted, records the links and numbers, and folds anything that went wrong into the checklist.

The platform rules are boring and specific, which is the point. Instagram leads with English and Japanese and puts Chinese after. Douyin and Weibo are all Chinese. Threads gets a shortened English and Japanese version. Douyin topics only count if they're formal clickable topics, capped at five, so they're verified blue before publishing rather than fixed afterwards — a plain-text hashtag looks identical in the editor and does nothing. Pinterest accepts only preset theme tags and shows roughly the first 800 characters of a description, so the searchable words go first. YouTube Shorts on desktop won't let you pick frame zero, only one of three auto thumbnails, so that platform carries a documented exception to the cover rule.

## Guardrails, because the model is fluent and sometimes wrong

The central lesson of running this system: a language model writes beautiful, confident copy about a lamp, and it will invent the year. One early draft dated a Luceplan Lola floor lamp to 1978; the verified design year is 1987, and the footage itself carried an on-screen "Salviati" that didn't match the caption at all. Nothing about the prose signalled the error. That's why verification sits before drafting in the pipeline rather than after it, and why a mismatch between footage and copy stops the whole publish and comes back to me. I decided that one by hand — use the video, correct the year — and the system learned to ask.

The other guardrails each come from a specific bad night:

- **Black-tail detection.** One video shipped with a 2.1-second black tail nobody caught, because everyone had watched the beginning. The pipeline now scans for black segments of 0.1 seconds or more before anything uploads, and a clean scan is a hard gate, not a suggestion.
- **Frame zero is the cover.** I design the first frame as the cover when I shoot. An automated run once picked a frame from 4.5 seconds in because it looked brighter, so cover selection is no longer a judgment the system gets to make.
- **Duplicate checks after interruptions.** Platform logins drop, sometimes at the exact moment of the publish click, and an error message doesn't tell you whether the post landed. The rule is to check the platform's own content list before any repost, every time, because a duplicate costs more than a delay.
- **Transcode first, distribute second.** Pinterest rejects my camera's original encoding outright, and Weibo warns that 720p hurts distribution. One normalized 1080×1920 file feeds every platform, which also means the checks above run once on the file that actually ships.
- **Declarations match reality.** The footage is real, so the standing declaration is original content with no AI disclaimer needed. AI helps with research, copy and distribution; it doesn't fabricate the product, and the copy never claims otherwise.

## What the human still does

I choose the lamps, shoot them, verify the facts, and make the calls the system escalates — a mismatched caption, a platform asking for something new, a piece whose maker can't be confirmed and has to be labelled that way. Taste and accountability don't automate well, and on an account about objects people might buy, they're the product. The pipeline's job is to make sure one person with taste can operate at a volume that used to need a small team, without the volume eating the accuracy.

## Current status

The system is live and in daily use. The most recent full run put one lamp on all seven platforms in an evening, each version adapted to its platform's language, topics and cover rules, with no duplicates. The back catalog is the open problem: Xiaohongshu is far ahead of the other platforms, and I'm deciding between migrating everything on a fixed cadence and migrating only proven performers ranked by saves. Commerce is deliberately outside this pipeline for now — product listings on the Chinese platforms are phone-app only, and I keep selling decisions separate from publishing automation.
