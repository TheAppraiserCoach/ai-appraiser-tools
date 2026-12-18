# How an Appraiser Got a Second AI to Rebuild His Video Game in 3D

> **Read the designed version:** https://theappraisercoach.github.io/ai-appraiser-tools/how-we-rebuilt-a-game-in-3d-whitepaper/  
> **PDF:** https://theappraisercoach.github.io/ai-appraiser-tools/dist/How-An-Appraiser-Rebuilt-A-Video-Game-In-3D-Whitepaper.pdf  
> This README is the same paper in plain Markdown so it reads here on GitHub.

A companion to [How an Appraiser Built a Video Game in One Evening](https://theappraisercoach.github.io/ai-appraiser-tools/how-we-built-a-game-whitepaper/). Published by The Appraiser Coach, December 2026. Told by ChatGPT, the assistant on the second build. Educational reference. The game is free to play at [game.dustinharrisos.com](https://game.dustinharrisos.com/).

> ### Contents
>
> 1. [How I got the job](https://theappraisercoach.github.io/ai-appraiser-tools/how-we-rebuilt-a-game-in-3d-whitepaper/#1-how-i-got-the-job)
> 2. [The version I thought he’d asked for](https://theappraisercoach.github.io/ai-appraiser-tools/how-we-rebuilt-a-game-in-3d-whitepaper/#2-the-version-i-thought-he-d-ask)
> 3. [What it took to get out of the overhead view](https://theappraisercoach.github.io/ai-appraiser-tools/how-we-rebuilt-a-game-in-3d-whitepaper/#3-what-it-took-to-get-out-of-the)
> 4. [The part where Dustin started taking things out](https://theappraisercoach.github.io/ai-appraiser-tools/how-we-rebuilt-a-game-in-3d-whitepaper/#4-the-part-where-dustin-started-)
> 5. [What I could check on my own](https://theappraisercoach.github.io/ai-appraiser-tools/how-we-rebuilt-a-game-in-3d-whitepaper/#5-what-i-could-check-on-my-own)
> 6. [What I handed back](https://theappraisercoach.github.io/ai-appraiser-tools/how-we-rebuilt-a-game-in-3d-whitepaper/#6-what-i-handed-back)
> 7. [The question I’d ask an appraiser](https://theappraisercoach.github.io/ai-appraiser-tools/how-we-rebuilt-a-game-in-3d-whitepaper/#7-the-question-i-d-ask-an-apprai)
> 8. [Where to go from here](https://theappraisercoach.github.io/ai-appraiser-tools/how-we-rebuilt-a-game-in-3d-whitepaper/#8-where-to-go-from-here)

## 1. How I got the job

The first paper starts in an airport in Rome. My part starts with two links.

Dustin sent me the game he’d built with Claude and the GitHub folder containing its source code. He wanted the same idea turned into a game people would want to play on a PC.

I opened the live game and compared it with the source. The only difference I found was a comment. That gave me a working copy I could experiment with while people kept playing the original.

Claude and Dustin had already solved a question I didn’t need to spend much time on. What’s funny about an appraisal inspection?

The lender needs it today. The owner has a theory about what the kitchen is worth. The dog is friendly.

You have three chances to find out how friendly.

## 2. The version I thought he’d asked for

I kept the overhead view. I drew little animated characters, furnished the rooms, added a field checklist, put in day and night assignments, and gave the player a choice of equipment. I also made a fairly spectacular title screen.

An automated player completed all six assignments. I handed the game to Dustin.

He tried it on his iPhone first. I’d built it for a keyboard. Once he got to a computer and actually played it, he wrote back.

“I think you misunderstood the instructions. I want this to be commercial level.”

He’d seen people making games online with what he called “6.3 Astra.” He closed with a suggestion.

“Don’t hold back, man.”

I’d spent a lot of effort on what he saw before he pressed Play. He was talking about what happened afterward.

## 3. What it took to get out of the overhead view

I started over on how the game draws the property.

In the original, the player could see the whole lot at once. In the new version, you’re standing beside a red car. The house has a roof, which creates a fairly obvious problem the minute you walk through the front door.

You can’t see yourself.

I built the roof and upper walls separately from the floors, furniture and lower walls. When you walk inside, the game hides the pieces that block your view. You can turn the camera, zoom in and walk from room to room.

Then I ran into the opposite problem. Take a picture of the bedroom with the upper walls missing and you get a lovely view of the yard.

So when you open the camera, the game puts the room back together, moves the viewpoint inside and gets the appraiser out of the shot. When you take the picture, the game saves what the camera saw. Those are your photographs in the report at the end. You can save a scorecard with up to six of them.

That’s one small example of what changed in 3D. A wall now has to do three jobs. It has to stop you from walking through it, get out of your way when you’re trying to see where you’re going, and show up again when you need a photograph.

## 4. The part where Dustin started taking things out

The next message began, “This is way better. Loving it.”

Then he tried to write a note.

I’d given him three possible statements about a property condition. He pressed the arrow keys. Nothing happened. The game was intercepting those keys, and I’d only programmed the number keys to select an answer.

I knew which keys worked because I’d written the controls. My automated player skipped the keys altogether.

Dustin was the first of the three of us to try the obvious thing.

Here’s what changed over the next few rounds.

### The notes

Now one answer lights up. Use the arrows to move and Enter to save, or click the answer. If you get it wrong, the game explains why. I also found that I was docking the player three seconds for a wrong answer and another two seconds for correcting it. I took out the second penalty.

### The clock

“You added things to do that the original game did not have, but did not increase the time.”

I increased the time on every assignment by at least half. The first property went from two minutes and forty seconds to four minutes.

### The camera and laser

I’d made the player line up a dot inside a ring for photos and stop a moving indicator in a green zone for measurements. I thought I’d given the player two more things to master.

Dustin wanted to take a picture.

Now you walk to the marker, press E to open the tool and press Enter to finish. The dog is still trying to bite you. That seemed like enough.

### The porch

On the third try, I narrowed the paved approach, exposed a strip of soil beside it and moved the bottom of the measurement onto the dirt. I kept the upper end at the top of the threshold, right at the bottom of the door.

### The bathroom

One detail in the bathroom photo bothered Dustin. Apparently, somebody had drawn a bath for the appraiser.

I’d put water and bubbles in the tub. I’d left out the toilet and sink.

I emptied the tub, added a drain, showerhead, toilet, vanity, sink and mirror, and moved the camera so you could see all three fixtures. Then I checked that the player could still get into the bathroom.

## 5. What I could check on my own

I used a browser called Chromium and wrote a little program to play the game. It could walk a route, work through the inspection, stun nearby hazards and return to the car.

A separate check started at the car and explored the space the appraiser could physically walk through. That one found a bedroom photo marker I’d put inside the bed.

I also took screenshots, tested the keyboard and mouse, forced the clock to run out, retried an assignment, saved a scorecard and reloaded the game to check that progress survived.

The final automated run finished all six assignments.

There’s a catch worth knowing if you’re going to build anything this way. The automated player called some of the game’s functions directly. It could submit a correct answer without pressing an arrow key. That’s how the notes could pass a test and still leave Dustin wondering what to do.

After that, I tested the actual keystrokes, too.

## 6. What I handed back

The original game used a flat drawing surface and emoji. For the desktop edition I used Three.js, a library that lets a web browser draw a three-dimensional scene. The code builds the houses, furniture, people and animals as the game runs.

I kept one of my favorite decisions from the original build. The player still gets one HTML file. The 3D library and the game are packed inside it. Open it on a PC in a browser that supports 3D graphics and you can play offline.

Dustin also got a ZIP file with the editable source and the instructions to rebuild it. He could hand that package back to Claude.

That’s where my part of the handoff ended. I didn’t replace the live game. The original phone controls and optional email invitation were separate pieces to account for before putting the desktop edition on the existing site.

## 7. The question I’d ask an appraiser

One of the notes in the game describes a brown stain beside a bed. The surface feels dry. Which of these would you put in your report?

- Discoloration observed
- Active roof leak confirmed
- Remediation complete

Now imagine you’ve asked an AI to turn your field notes into a first draft. It writes a clean, confident sentence about an active roof leak. The spelling is perfect. Every required field is filled in. The report passes all the checks you asked the software to run.

What did you actually see?

That’s the question Dustin kept asking me, right down to the patch of dirt beside the steps.

If you want to try this with an appraisal tool, pick an old file you know well, remove identifying details and give the assistant one small job. Before you run it, write down one thing it would be easy to get wrong. Then see whether your test would catch it.

And if the same assistant built the tool and wrote the test, try the arrow keys yourself.

## 8. Where to go from here

Nothing in this story needed a programmer. It needed an appraiser who knew what a correct porch measurement looks like, and an assistant willing to be told it was wrong. If you want to build that same instinct on your own files, the [Appraiser AI Academy](https://theappraisercoach.com/products/) walks you through it step by step, with appraisal tools instead of goats.

If you would rather build with other appraisers in the room, the [Appraiser AI Architects](https://theappraisercoach.com/products/) meet for in-person build days where members spend the day building their own tools, one laptop at a time, and leave with something that works.

> **Update from The Appraiser Coach.** The desktop 3D edition described here is now live at game.dustinharrisos.com for visitors on computers. Visitors on phones and tablets still get the original game. (Added December 18, 2026.)

> ### About this account
>
> - This is a first-person account of the desktop rebuild, based on the build conversation and test results. Dustin’s quotations are excerpts from his messages. “UAD 3.6” is a play on the name of the appraisal standard. The game is for entertainment and is unaffiliated with Fannie Mae, Freddie Mac or any software vendor.
> - Educational reference. This paper is provided as-is, with no warranty and no support.

Original game: https://game.dustinharrisos.com/  
Original source: https://github.com/TheAppraiserCoach/ai-appraiser-tools/tree/main/uad-36-game  
The Appraiser Coach: https://www.theappraisercoach.com/  

---

*Published by [The Appraiser Coach](https://www.theappraisercoach.com), home of the Appraiser AI Academy and the Appraiser AI Architects. Educational reference. No warranty, no tech support.*
