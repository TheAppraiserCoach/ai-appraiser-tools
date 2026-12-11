# How to Get AI to Write and Post Your Blogs Automatically

A white paper for appraisers: have your AI read your blog, learn your voice, pick local search topics and save one draft a week, ready for you to publish.

::: {.meta}
Published by The Appraiser Coach, December 2026. Written for appraisers who want an AI assistant to keep a local blog going every week. It works with WordPress, and it also works without it.
:::

::: {.disclaimer}
### Read this first

- **This is a pattern, not a product.** There is no app to download. It describes what one appraiser built with an AI assistant, in enough detail that yours can build the same.
- **The AI writes the posts and puts them on your site. You press the final button.** The title says "automatically," and the writing and posting of drafts really is automatic. Publishing is not, on purpose. Nothing in this paper goes live without you clicking Publish. Keep it that way.
- **No promises about Google.** A blog can help your site look like the local expert. It does not guarantee a ranking or a single phone call. Check your results after a couple of months (section 9).
- **Check every fact.** An AI draft can be wrong. You are the licensed appraiser. Your name is on the site.
- **Keep client information out.** Use general stories and never a client name, address or private deal.
- **Not legal or tax advice.** No warranty and no tech support. If you build it, you own it.
:::

## 1. What this is and why an appraiser would want it {#why}

Most appraisal websites have a blog that stopped growing years ago. Google likes sites that show real, local, recent knowledge. A homeowner searching "date of death appraisal Idaho" or "divorce appraisal Idaho Falls" will often hire the appraiser who clearly knows the answer.

The goal here is not to win readers. Most people will never read the blog. The goal is to give Google one honest, local, expert page a week, written in your voice, with your towns in it.

What this paper builds:

1. A **voice file** so the AI writes like you, not like a robot.
2. A **topic list** chosen for local search, not for what sounds clever.
3. A **draft maker** that writes one short post a week and runs a quality check first.
4. A **gate**: the post lands as a draft, you read it, and you decide.

In the example in this paper, the whole setup took one working session with Claude Code, including fixing problems along the way.

## 2. The whole thing in four boxes {#shape}

| Box | What it is | Who does it |
|---|---|---|
| 1. Voice file | A one-page description of how you write, built from your own posts | AI builds it, you correct it |
| 2. Topic list | A ranked list of posts to write, with notes on which ones need facts only you know | AI proposes, you approve |
| 3. Draft maker | Writes one post a week, checks it against your rules, saves it as a draft | AI, on a schedule |
| 4. You | Read the draft Friday, fix it, click Publish | You, five minutes |

If you do not have WordPress, boxes 1, 2 and 4 still work. Only the "save it as a draft on my website" part changes (section 6).

## 3. Step one: have the AI read everything you have already written {#voice}

Ask your AI to read all of your existing blog posts and build a voice file. In our case that was 11 posts. It found things nobody had noticed:

- Three older posts still used the firm's **old company name**, which splits your name for Google.
- One post had a results table that had collapsed into a pile of lines.
- Most older posts were 600 to 2,400 words, far longer than the owner wanted to write now.

The voice file records how you actually sound: your analogies, your humor, your local references, and what you never do. It also records your hard rules. Ours were: 300 words or fewer, punchy and real, no em dashes, always the current company name, always a draft.

**Prompt to use:**

```
Read every blog post on my website [your address]. Build me a voice file: how I
sound, the analogies and stories I use, the local places I mention, and what to
leave behind from the older posts. Then list any problems you find in the old
posts, such as an old company name or broken formatting. Do not change anything
on the site yet.
```

Then fix the old posts. Ask for the specific change you want, such as the company name everywhere, and make the AI back up the originals first and confirm the change on the live page.

## 4. Step two: study blogs you admire, and borrow ideas, never words {#study}

Pick a few appraiser blogs in other cities that you like. We studied four. The AI looked at titles, length, headings, how often they post and what topics they cover.

| Blog | What we took from it |
|---|---|
| A large California appraiser blog (1,590 posts) | The plain question posts bring lasting traffic. The clever market-commentary titles do not. |
| An Alabama appraiser blog | Question titles with the city name, real headings, and posts written for agents as well as homeowners. The best model for local search. |
| A North Carolina firm | Posts tied to local county tax news, plus niche topics. It also posts short "we were at the local Realtor group" updates. |
| An Ohio appraiser blog | Mostly a warning. It posts off-topic filler that dilutes its expert status. |

**The rule: copy the idea, never the text.** Another person's wording, rewritten, can be flagged as duplicate content and does nothing for your "local expert" signal. Use their topics and structure. Fill it with your stories, your towns and your numbers.

**Honest finding:** all four write about 1,100 to 1,500 words a post. A 300 word post is less likely to rank on its own. We kept 300 words because that is what the owner will actually keep up with, and we decided to check results after eight weeks and revisit.

## 5. Step three: choose topics by local search, and say what you do not know {#topics}

Do not ask "what is a fun topic?" Ask "what would someone about to hire an appraiser type into Google, and who is already answering it?"

We ran a few searches for each candidate topic and looked at who ranked:

- **Crowded:** "how much does a home appraisal cost in [town]". The first page was national cost sites. Worth writing later, but harder.
- **Open:** estate and date of death appraisals, divorce appraisals, and appraisers in a smaller resort or rural area. The results were directory listings and generic national articles, with no local appraiser competing.

Your AI has no keyword tool unless you give it one, so this is a judgment from live search results, not a measurement. Say so when you present it.

**Mark topics that need your facts.** Any topic that needs a fee, a local rule, a deadline or one of your own stories gets flagged "needs input" and the AI skips it until you supply the facts. Ours were pricing, water rights, property tax appeals and a new reporting standard.

**Give the AI a story bank.** List the real stories it may use (for example, a purchase that appraised below contract and what happened next). Tell it that anything else, a made-up client, statistic, law, deadline or price, is forbidden. This is the single most important protection against an AI inventing things under your name.

## 6. Step four: connect it to your website {#connect}

This is where people get stuck, so here are both paths.

### If you have WordPress

This is what we did. You need to be able to log in to your WordPress dashboard.

::: {.steps}
1. Log in to your WordPress admin and click **Users**, then **Profile**.
2. Scroll to the bottom to a box called **Application Passwords**.
3. Type a name such as "AI blog drafts" and click **Add New Application Password**.
4. WordPress shows a password **one time**. Copy it.
5. Give your AI three things: your site address, your WordPress username, and that password. Ask it to save them in a private file on your own computer that only you can read.
6. Ask it to test the connection by only **reading** your recent posts. Do not let it change anything yet.
:::

**Notes from our setup:**

- **Password in a chat.** We pasted the password into the chat, which sends it to the AI company like any message. If that bothers you, ask your AI to show you how to put it in a private file yourself.
- **Use less access if you can.** We used the owner's administrator login because it was already available. That is more access than a drafting tool needs. Next time, we would create a separate WordPress user with the **Contributor** role. A Contributor can write drafts but cannot publish. Ask your AI to test that this works on your site.
- **To cut it off at any time:** Users, Profile, Application Passwords, then **Revoke**.
- **If your site uses a security plugin or a login code,** application passwords may be switched off. Ours worked even though the dashboard login needs a code from a phone app, which is exactly why we used one. If yours is off, ask your web person to enable it.
- **If you see a 403 error,** a firewall is probably rejecting the AI's connection. Ask your web person or host to allow it.

### If you do not have WordPress, or are not sure

You still get the value. The only difference is who puts the draft on the site.

- **Easiest:** the AI writes the finished post, with the headline, the search description and the focus phrase, in a document or an email to yourself. You copy it into your site's blog editor and publish.
- **Next step up:** many website builders let outside tools create blog drafts, but the details differ and change over time. Ask your AI to check your platform's current documentation and tell you whether it can create blog drafts and how to connect.
- **If you have a web person:** ask them to set up a limited login that can only create drafts, and to confirm that application or API access is allowed on your site.

**Prompt to use if you get stuck:**

```
I want you to save blog posts as DRAFTS on my website. My website runs on
[WordPress / Wix / Squarespace / GoDaddy / I am not sure]. Check the current
instructions for that platform, tell me whether this is possible, and walk me
through connecting one step at a time. Tell me exactly what to click. Test by
reading only before you create anything. Never publish.
```

## 7. Step five: give the AI rules it must pass before it saves anything {#gate}

A draft maker should check its own work and save nothing if the draft is bad. Ours checks:

- 150 to 300 words.
- No dashes used as punctuation, and the current company name only.
- At least two headings and at least two real towns from your service area.
- The focus phrase appears in the first 100 words.
- A title of 60 characters or fewer, and a search description of about 150 characters that names your company.
- No dollar figure that is not on your approved list.
- No wording like "studies show" or "guaranteed."
- A link to your contact page at the end.

If a draft fails, it gets one more attempt. If it fails again, the job saves nothing and tells you so. A missed week is better than a bad post.

## 8. Step six: put it on a schedule, and give yourself a reminder {#schedule}

Pick the level that matches how much you want to set up.

| Level | How it works | Effort |
|---|---|---|
| Manual | Every Friday you type "write this week's blog post." | Almost none |
| Scheduled task | Ask your AI to run the job weekly using a scheduling feature in your AI tool | Low |
| Timer on your computer | The AI sets up a weekly timer on a computer that stays on (ours runs Fridays at 6 AM) | Medium, and the computer must be on |

Ours then sends a text-style reminder at 8 AM Friday with a link to the draft, because a draft nobody opens does nothing. Use whatever reminder you already look at: a phone reminder, a calendar event or a message.

**One post a week.** If you already published this week, the next draft waits until next Friday. Tell the AI the rule so it does not pile up extra drafts.

## 9. What went wrong, and what we learned {#built}

Being honest about the bumps is the useful part.

1. **The AI wrote a second draft the same week** you already published. Fix: one post a week, stated as a rule.
2. **The site's firewall blocked the script** with a 403 error. Ask your web person to allow it.
3. **The quality check was too strict at first.** It flagged the dash in a bullet point and wanted the focus phrase word for word. Test your checks against a real draft.
4. **The AI claimed "decades" of experience** when the owner has about two, and it took a shot at real estate agents, who send him work. Both are now written rules: never claim more experience than the facts, and never knock agents, lenders or other appraisers.
5. **A privacy filter blocked the email notice.** We switched to a text-style reminder. Expect to adapt.
6. **Old content needed cleanup first.** The best draft maker cannot fix a website whose name is wrong in four places.

**What we do not know yet:** how much traffic this brings. It was built in one day, so there are no results to report. Set up Google Search Console (it is free) and look after about eight weeks. If posts are getting almost no impressions, try longer posts or fewer, deeper ones.

## 10. What it costs {#cost}

- **An AI plan** that includes the coding assistant you use. We used the owner's existing subscription, so there was no extra per-use charge.
- **WordPress** was already in place. No new software was bought.
- **Your time:** one working session to build, then about five minutes a week to read and publish.

## 11. Prompts to copy {#prompts}

**Build the voice file**

```
Read all the posts on my blog and build my voice file. Include my hard rules:
[your word limit, dashes, company name, always a draft].
```

**Find topics**

```
Look at what ranks in Google for these topics in my area: [topics, towns].
Rank the topics by how likely a searcher is to hire an appraiser and how weak
the local competition is. Say plainly what you could not measure.
```

**Study other blogs**

```
Study these blogs: [web addresses]. Report titles, length, headings, how often
they post, and what topics work. Give me ideas and structure only. Never copy
their wording. Then translate the best topics to my area.
```

**Write one draft**

```
Write one blog post in my voice file on this topic: [topic]. Use only the real
stories in my story bank. Do not invent clients, statistics, laws, prices or
deadlines. Save it as a draft, never publish, and show me the link.
```

**Fix a problem**

```
Something went wrong: [what you saw]. Explain it in plain English, tell me the
likely cause, and tell me exactly what to click or change. Do not change
anything on my site until I say go.
```

## 12. Guardrails you should not skip {#guardrails}

- **You publish, not the AI.** Keep the draft gate.
- **Use the least access that works,** and know how to revoke it.
- **Never let the AI invent** a story, statistic, law, deadline or price.
- **Never copy** another blogger's text.
- **Back up** what you change before you change it.
- **Read every draft.** Your license, your name.
- **Write to be useful.** If a post would not help a real homeowner, do not publish it.

::: {.disclaimer}
### Repeat of the disclaimer

This is a pattern, not a product. It is not legal, tax or professional advice, and it comes with no warranty and no tech support. The AI drafts and you publish. Check every fact, protect client information, and make no promise to anyone about search rankings.
:::
