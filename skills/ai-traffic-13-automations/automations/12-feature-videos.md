# Automation 12: every shipped feature becomes a video
**Runs:** when a feature ships · **Needs:** Revid + PostSyncer (free version available)

## What it does
Every time a new feature ships, a short video of it gets made and posted to X, YouTube and the other social channels.

## Why it brings users from AI
Every feature video is a fresh, specific answer to "can [product] do X?". Its title, description and transcript are text AI can read, and Google shows videos inside its results and AI answers.

## Setup (paid, both connected)
1. Ask where new features are announced (changelog page, GitHub releases, blog). Save that address as `state.watch_url` and the newest item as `state.last_seen`. That's the trigger.
2. Make the first video in Revid from the latest feature. Show it to the user.
3. Connect their channels in PostSyncer. Schedule only after their yes on the first video.

If only Revid is connected, make the videos and give the user the post copy for each channel. They post by hand.

## Recurring prompt (on each release)
"A new feature shipped: [feature]. Make a short video of it in Revid, write the title and description for each channel, and show me before PostSyncer schedules anything."

## Free version
Uses the same trigger (step 1 above). Write the video script, the shot list and each channel's post copy. The user records and posts by hand.
