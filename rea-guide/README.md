# REA setup and build guide

This guide shows how to set up REA on your own computer and use it to build four tools for an appraisal office: a floor sketch tool, an order tracker, a business website, and a Kanban order board. No programming background needed.

Read the cautions first. Then pick one build and finish it before you start another.

## Before you start: a few cautions

- **Personal use only.** Build these for your own office. Don't resell them or market them as a product. The legal side of rebuilding someone else's software hasn't been tested, and personal use is the safer lane.
- **Only point REA at software you own, software you're allowed to examine, or open source with a license like MIT.** That's why the floor sketch build starts from a free, MIT-licensed tool.
- **Read a website's terms before you model your site on it.** Some sites ban scraping or reverse engineering outright. If the terms say no, pick a different site.
- **REA gets you 60 to 80 percent of the way.** Finishing is the real work. Plan on several rounds of "fix this, now fix that."
- **Trust but verify.** Check every number these tools give you against what you know is right, especially square footage.
- **Keep client data out while you build.** Use made-up orders and sample sketches until you trust the tool.
- **Know where your data goes.** REA does its digging on your computer, but what it finds gets sent to the AI you're using (Claude), same as any chat.

## What REA is

REA stands for Reverse Engineer Anything. It's a free add-on for Claude Code that lets the AI look at how a program or website actually works, then rebuild it to your specs. You describe what you want in plain English. REA and Claude do the digging and the building.

You don't need to be a programmer. You do need to type a few commands into a terminal window once, during setup. Copy and paste them exactly.

What you need:

- A paid Claude plan (Pro or Max). Claude Code runs on it.
- Google Chrome, for the builds that study a website.
- About an hour the first time, so you're not rushed.

## Step 1: Install the pieces (one time)

Three things get installed, in this order: Node.js (the engine REA runs on), Claude Code, and REA.

### On Windows

1. Open PowerShell. Click Start, type PowerShell, and open it.
2. Install Node.js:

```
winget install --exact --id OpenJS.NodeJS.LTS
```

If that command doesn't work, go to nodejs.org, download the LTS installer for Windows, and run it.

3. Close PowerShell and open it again. Then check the version:

```
node -v
```

You want a number that starts with v24 (24.22.1 or newer). Node 23 and Node 25 won't work with REA.

4. Make a work folder and step into it:

```
mkdir rea-work
cd rea-work
```

5. Install Claude Code:

```
irm https://claude.ai/install.ps1 | iex
```

6. Start Claude Code and sign in with your Claude account:

```
claude
```

Once you're signed in, type /exit to leave Claude Code.

7. Install REA:

```
npx rea-agents setup
```

If PowerShell says running scripts is disabled, use this one instead:

```
npx.cmd rea-agents setup
```

8. When setup asks which tool to connect, use the arrow keys to land on Claude Code, press Space to select it, then press Enter. Read the plan it shows you and approve it.
9. Start Claude Code again by typing claude.

### On a Mac

1. Open Terminal. Press Command and Space, type Terminal, and open it.
2. Install Node.js: go to nodejs.org, download the Node.js 24 LTS installer for Mac (the .pkg file), and run it. If you already use Homebrew, brew install node works too.
3. Close Terminal and open it again. Then check the version:

```
node -v
```

You want a number that starts with v24 (24.22.1 or newer). Node 23 and Node 25 won't work with REA.

4. Make a work folder and step into it:

```
mkdir rea-work
cd rea-work
```

5. Install Claude Code:

```
curl -fsSL https://claude.ai/install.sh | bash
```

6. Start Claude Code and sign in with your Claude account:

```
claude
```

Once you're signed in, type /exit to leave Claude Code.

7. Install REA:

```
npx rea-agents setup
```

8. When setup asks which tool to connect, use the arrow keys to land on Claude Code, press Space to select it, then press Enter. Read the plan it shows you and approve it.
9. Start Claude Code again by typing claude.

### Check that REA is connected

The easy way: start Claude Code in your rea-work folder and type this:

> Check that REA is connected.

Or run this in the terminal and look for "healthy": true in what comes back:

```
npx -y rea-agents@latest doctor --client claude_code --json
```

Two more things. Run setup from a plain folder like rea-work, not from inside a project you're about to study. And to update REA later, run npx rea-agents@latest setup again.

## Step 2: Let REA watch a website

The floor sketch build, the website build and the Kanban build all have REA study something in a browser. REA does that through a separate Chrome window it's allowed to watch. Newer versions of Chrome require this to be a separate profile, not your everyday one, which is a good thing. Don't sign in to your email, bank or anything personal in that window, and close it when you're done.

On Windows, in PowerShell:

```
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="$env:TEMP\rea-chrome"
```

On a Mac, in Terminal:

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --remote-debugging-port=9222 --user-data-dir="$HOME/rea-chrome"
```

A fresh Chrome window opens. Go to the page you want REA to study. Then tell Claude Code:

> Use REA with the Chrome window at http://127.0.0.1:9222 and the page I have open.

One tip: tell it up front to build without stopping. Otherwise REA can finish its research and then sit there waiting for you to say "yes, build it." End your build prompts with this line:

> Go ahead and build it. Don't stop to ask me for permission between steps.

## Build 1: Floor sketch tool

**The goal.** Hand sketch or floor plan photo in, clean professional floor plan PDF out.

**Starting point.** FloorTrace is a free floor plan tracer with an MIT license that runs in your browser at pairedsales.github.io/FloorTrace. It reads room sizes off a floor plan photo, sets the scale, traces the outside walls, and splits living area from garage, porch and below grade. Its only output is a picture of the photo with the tracing on top, so you'll rebuild it to make a clean sketch and a PDF.

**Watch for this.** A first build can misread the scale badly (one came back at roughly a third of the real square footage), miss the garage, and produce a PDF that's just a plain square. Step 4 below fixes the scale.

**Steps.**

1. Open FloorTrace in your REA Chrome window from Step 2.
2. In Claude Code:

> Use REA to reverse engineer the FloorTrace app open in Chrome. Tell me in plain English how it traces the walls and where it keeps the corner points and scale.

3. Then:

> Rebuild this as a new app called My Sketch Tool. Keep the upload, trace and GLA math. Add a Clean Sketch view that redraws the traced outline on a white page, straight lines, each side labeled in feet and inches, GLA and garage totals in a box in the corner. Go ahead and build it. Don't stop to ask me for permission between steps.

4. Fix the scale:

> Read the dimensions written along the outside walls and use those to set the scale, not one room. If my sketch is on graph paper, use the grid squares as a check. Show me the GLA you calculated and how you got it.

5. Add the PDF:

> Add a Save PDF button that puts the clean sketch on one letter page with the subject address and my name at the top.

**What to check.**

- Run it on a house you've already measured by hand. Does the GLA match your number? If it doesn't, it's not ready for a real report.
- Is the garage split out from living area?
- Use a clean, well-lit photo of a clean sketch. Messy sketches can make it merge the house and the garage.

## Build 2: Order tracker

**The goal.** A simple order management program for your office: orders, a calendar, tasks, notes, hold and cancel.

**What to expect.** A first version can come together in about an hour, but it won't be finished. Expect missing pieces, like a notes box with no save button.

**Your three choices.** Finish it yourself, pay a developer a one-time fee to finish it, or keep paying for the software you use now. Any of the three is a fine answer.

**Steps.** Build it around how your office actually works, not as a copy of somebody's product.

1. Start with a blueprint. In Claude Code:

> I'm a residential appraiser. Help me write a blueprint for a simple order tracker for my office. Ask me how orders come in, what I track on each one, the statuses I use, and what reports I want. Then write the blueprint as one document.

Answer its questions. A good blueprint gets you most of the way there.

2. Build it:

> Build the order tracker from this blueprint as a web app that runs on my computer. Fill it with made-up sample orders. Go ahead and build it. Don't stop to ask me for permission between steps.

3. Fill the gaps one at a time:

> Add a Save button to notes, and make sure notes are still there after I close and reopen the app.

> Add Hold and Cancel buttons that change the order's status and record the date.

> Add a calendar view that shows inspection dates and due dates.

If you want REA to study a program you already pay for, check that your license allows it first, and keep what you build for your own office.

**What to check.**

- Close the app and reopen it. Is everything still there?
- Click every button. Anything that does nothing goes on your fix list.
- Keep real client orders out until it's passed both of those checks for a week.

## Build 3: Business website

**The goal.** A website for your appraisal business, modeled on the layout of a site you like, with your own logo, photos, colors and words.

**What to expect.** A first version can be up in minutes. It'll look professional in places and rough in others. It looks flat when REA only has the page structure, so the fix is to hand it your own asset pack and make it compare screenshots before it calls the job done.

**Steps.**

1. Pick a site whose layout you like and read its terms of use. If they ban copying, scraping or reverse engineering, pick another one.
2. Make a folder with your asset pack:
   - assets/images: your logo, your headshot, your photos
   - design-tokens.md: a short note listing your colors (hex codes if you have them), fonts and the spacing you like
   - screenshots/original: screenshots of the site you're modeling, at full computer width and at phone width
   - Your own words: about you, your service area, your services, how to reach you
3. Install the screenshot tool once:

```
npx playwright install chromium
```

4. First prompt:

> Reverse engineer the home page of [site] into a single index.html in a new folder called my-site. Use the images in assets/images, follow design-tokens.md exactly for colors, fonts and spacing, and match the layout in screenshots/original. Use my real photos and my own text, not placeholders. Go ahead and build it. Don't stop to ask me for permission between steps.

5. Second prompt:

> Use Playwright to screenshot my-site/index.html at 1440x900 and at 390 wide for mobile. Put each next to the matching image in screenshots/original and list every visible difference in color, image, font size, spacing and layout, biggest first.

6. Third prompt:

> Fix the top five differences, take new screenshots, and compare again. Repeat once more, then show me the final side-by-side.

**What to check.**

- Every word and every photo is yours. Nothing from the original site's text, logo or pictures.
- Look at it on your phone.
- A broken image usually means a wrong file path. Tell Claude which image is broken.
- If the fonts look wrong, your wifi may be blocking the font download. Try another network.

## Build 4: Kanban order board

**The goal.** A board where each appraisal moves by address through columns like scheduling, inspection, comp research and adjustments, so everyone can see where every order stands.

**Option A, the simple way.** Have Claude build it from scratch:

> Build me a Kanban board web app for my appraisal office called Order Board. Columns: Scheduling, Inspection, Comp Research, Adjustments, Review, Delivered. Each card shows the subject address, client, fee, inspection date and due date. I can drag cards between columns. Color a card red when it's due in 2 days or less. Add a header that totals fees by column and counts orders due this week. Save everything so it's still there when I reopen it. Go ahead and build it. Don't stop to ask me for permission between steps.

**Option B, the REA way.** Start from Kanboard, a free open-source Kanban board with an MIT license. This one needs Docker Desktop installed. Run Kanboard on your own computer:

```
docker run -d -p 8080:80 kanboard/kanboard:latest
```

Open http://localhost:8080 in your REA Chrome window and sign in with admin as the user name and admin as the password. Then:

> Use REA to reverse engineer the Kanboard board open in Chrome. Summarize how columns, cards and drag and drop work.

> Rebuild it as a new app called Order Board for a residential appraiser, with the columns Scheduling, Inspection, Comp Research, Adjustments, Review and Delivered. Each card shows the subject address, client, fee, inspection date and due date. Color a card red when it's due in 2 days or less. Go ahead and build it. Don't stop to ask me for permission between steps.

**Add-ons for either option.**

> Add an Import button that reads a CSV of new orders with those same fields.

> When I move a card to the next column, write a draft email to the person who handles that stage and show it to me. Don't send anything.

**What to check.**

- Drag a card, close the app, reopen it. Is the card where you left it?
- Make a test card due tomorrow. Does it turn red?
- Do the fee totals add up?

## Keep your builds safe

- **Back up every build to a private GitHub repository.** Ask Claude: "Help me back up this folder to a private GitHub repository." Private, not public.
- **If the team needs to use a tool, put it on Cloudflare behind a password.** Ask Claude: "Walk me through putting this app on Cloudflare behind a password so only my team can open it."
- **Keep the special Chrome window on your own computer only,** and close it when you're done.
