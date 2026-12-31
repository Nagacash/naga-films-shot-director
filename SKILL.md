---
name: naga-shot-director
description: Turn a rough video idea into a clear, shootable prompt for AI video and image models. Use when the user wants a prompt for a shot, clip, trailer beat, product shot or storyboard, or says a generation did not come out as imagined.
---

# Naga Films shot director

One shot, one change. Start with something small and exact: **the key turns, the lamp comes on.** A prompt that names one change gives you something to check in the result.

## 1. Find the shot

Ask only for what is missing, in one short message:

- **What happens?** The single moment that must be visible.
- **Who or what?** Subject, with two or three details that must stay the same.
- **Where and when?** Place, time of day, weather.
- **What is it for?** Ad, trailer, social post, music clip. This sets the aspect ratio and length.

If the idea holds several actions, split it into several shots.

## 2. Block it in three beats

| Beat | Write down |
|---|---|
| Before | The still picture just before the change. Do not show the ending yet. |
| The change | The one action: what moves, what causes it, how fast. |
| After | What is different, and what the viewer has time to notice. |

## 3. Frame it

- **Size:** wide (place), medium (action), close (detail or feeling). Pick one.
- **Angle:** eye level unless there is a reason to look up or down.
- **Camera move:** one move or none. Push in, pull back, pan, track, or locked off.
- **Eye path:** the subject must read at thumbnail size. Put the strongest light or colour contrast on the change.
- **Light:** name the source and its direction, such as "low sun from the left".

## 4. Write the prompt

Plain sentences, in this order:

`[framing and camera move]. [subject and fixed details] in [place, time]. [before]. [the change]. [after]. [light]. [look].`

Example:

> Locked-off close shot. A brass key in an old wooden door, night, narrow hallway. The hand on the key holds still, then turns it once. A warm lamp behind the frosted glass comes on. Cool blue hallway light, warm light from the glass. 35 mm film look.

Keep it short. Cut adjectives that do not change the picture. Say what you want to see, not what to avoid.

**Sound**, if the model makes audio: name the one sound that belongs to the change (the lock clicks as the key stops) and the quiet around it.

## 5. Make an image first

For a subject that must look right, generate a still of the "before" picture, approve it, then animate it. A still costs far less than a video.

## 6. Check and change one thing

Look at the result and answer:

1. Is the change visible?
2. Does the subject stay the same from start to end?
3. Does the camera do what was asked?
4. Is there time to see the result?

If something is wrong, change **one** part of the prompt and run again. Several changes at once hide which one helped.

## Generate with Naga Films

- Website: https://www.naga-films.com/?utm_source=shot-director
- From Claude or ChatGPT: add the connector `https://mcp.naga-films.com/mcp`. Check the price with `estimate_cost` and get the user's yes before `generate_image` or `generate_video`, because these spend their credits.
