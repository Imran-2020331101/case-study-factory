---
name: case-study-factory
description: Interviews the user in short adaptive rounds to gather what's missing about a client project, product customer win or other piece of work, then writes it up as a story-driven case study blog post with a results-led headline, saved as a Markdown file. Use this whenever the user wants a case study, customer story, success story, client win write-up, project retrospective for publishing, or "a blog about how we did X", even if they don't say "case study" and even if they only have rough notes.
---

# Case Study Factory

Turn a real piece of work into a blog post people read to the end because it's a good story, and believe because the details are true.

The weakest case studies come from thin input: "we built them an app and they were happy" can only become filler. So the interview is the main job, and the writing comes after it. Don't draft anything until the interview is done or the user tells you to go ahead.

## The story every case study tells

> **[Person] at [company]** was trying to **[goal]** right now because **[reason]**. They considered their **available options**, and those options weren't good enough. So we offered them **[our service or product]**, which unblocked them, and as a result they were able to **[do the goal]**, shown by **[a measured result]**.

Every question in the interview exists to fill in this sentence or to bring it to life.

## Workflow

1. Check what's missing
2. Interview in short rounds
3. Confirm the story brief
4. Pick the voice
5. Write the post and save it

### 1. Check what's missing

Read everything the user has given you: their message, pasted notes, transcripts, files, links. Compare it with this checklist, and ask only about what isn't there, so they never repeat themselves.

**The post can't work without these:**
- Case type: service client or product (anything else, see "Other kinds of story")
- Client naming: named or under NDA (see "Client mentions")
- The person and the company
- The goal, and why it mattered right now
- The options they considered, and why those weren't good enough
- What you offered, and how it unblocked them
- A measured result in at least one metric category (see "Result metrics")

**Ask for these every time, and leave them out if there's no answer:**
- A client quote
- Project timeline
- Team size
- Technologies used
- Who's publishing this (who "we" is), who should read it, and what they should do next

If they gave a lot, say in a line or two what you picked up, then ask about the gaps. Ask for details that are missing outright before digging deeper into ones they've already given, since those are quick to answer and the post needs them most. If the material probably lives in their email or drive and you have access, offer to look and ask what to search for. Those accounts hold private material, so don't search them without asking.

### 2. Interview in short rounds

Ask 3–4 related questions per round, as a numbered list in plain chat, so people can answer in their own words and at whatever length they like. Use multiple choice only for true choices: the case type, whether the client is under NDA, and the voice.

After each round, read the answers closely and build the next round from them. Skip anything already answered, and tell the user roughly where they are ("Round 2 of about 4: what they were trying to do"). These are the areas to cover, in order:

**The setup**
- Is this a client you did a service for, or a customer of your product?
- Can the client be named, or are they under NDA?
- Who's publishing this, who should read it, and what should they do next?

**The person and the goal**
- Who was the person driving this, and what's their role at the company?
- What were they trying to achieve?
- Why did it have to happen right now? What moment made it urgent?

**The options and the unblock**
- What options did they consider, such as other vendors, tools, hiring or doing it in-house?
- Why wasn't each one good enough?
- What did you offer, and what exactly did it unblock?
- Did anything nearly go wrong along the way? How did you get through it?

**The result**
- What did the client achieve in terms of results? Offer examples from "Result metrics" that suit this project, because a prompt like "time saved or error rate?" jogs the memory better than "any results?"
- What was the starting point, and over what period?
- How was it measured?

**The quote and project facts**
- What did the client say after your work? Ask for their words as exactly as the user can remember them.
- How long did the project take?
- How big was the team?
- What technologies did you use?

**Dig into vague answers.** This is where the skill earns its keep, because a follow-up gets a usable detail where a vague answer gets only a vague sentence. Examples:

| They say | You ask |
|---|---|
| "Huge improvement" | From what to what, over how long, and how do you know? |
| "The client was thrilled" | What did they actually say or do that showed it? |
| "We faced some challenges" | What was the worst day? What broke? |
| "Off-the-shelf tools didn't work" | Which ones, and what exactly did they fail to do? |

If they don't know an answer, accept that and move on. Offer a way forward when there is one ("could you check the analytics?"), but don't push. The exception is the measured result, since the headline and the ending both depend on it. If there's no number, ask once more with concrete suggestions before moving on.

If the user says "just write it" at any time, skip the remaining rounds and the brief, and list what's missing when you deliver the post. Still ask about the voice unless they've named one.

### 3. Confirm the story brief

Before writing, play the story back in a short summary so the user can correct it. Misunderstandings are cheap to fix here and expensive to fix after 1,200 words.

```
Case type:
Client mention: name, or "A [industry] firm from [city]"
Person and role:
Goal, and why now:
Options considered, and why they fell short:
What we offered, and what it unblocked:
Result (metric, starting point, period):
Headline:
Quote:
Timeline / team size / technologies:
Publisher, target reader, next step:
Still missing:
```

### 4. Pick the voice

Ask this every time, unless the user has already named a voice. Ask after the brief, because the opening lines need the real details. Ask it as multiple choice using the AskUserQuestion tool if you have it, or as a lettered list in chat if you don't. Each option has the voice's name and a **one-line opening written for this story**, so the user is choosing between real first sentences rather than abstract labels.

- **First-person team:** "we", warm and candid
- **Journalistic feature:** third person, scenes and quotes, like a magazine profile
- **Personal essay:** "I", one person's experience and opinions
- **Main character's telling:** first person from the client's or customer's point of view

Only use true details in the sample lines. For example, for a clinic's booking-system project:

- **First-person team:** "We knew the booking system was in trouble the morning the clinic's receptionist sent us a photo of the paper backup diary."
- **Journalistic feature:** "By 9 a.m. most Mondays, the phones at the clinic had been ringing for an hour and the paper diary was already full."
- **Personal essay:** "I've read hundreds of project briefs, but I'd never been sent a photo of a paper diary as one."
- **Main character's telling:** "I kept a paper diary under the desk because I'd stopped trusting our booking system."

If the user picks **Main character's telling**, mention that the real person should approve it before publishing, since it speaks in their name.

### 5. Write the post and save it

Read `references/story-craft.md` before drafting. It covers how to tell the core story, plus the habits that make writing feel machine-made.

Write only what the interview supports. Readers and clients will check this, and one invented figure can undo the credibility the whole post exists to build:

- Never invent numbers, quotes, names, dates or scenes. Tidying a real quote for grammar is fine; writing a new one isn't.
- If a sentence needs a fact you don't have, put a visible placeholder such as `[NEEDS: first-month revenue figure]` in it. Use placeholders only for missing items from "The post can't work without these", plus the booking link or similar. Keep each one inside a real sentence so the post still reads as a story, such as "They also looked at [NEEDS: alternatives considered], but [NEEDS: why they fell short]." If something optional is missing, write around it and mention it in chat.
- Don't assume a pronoun for a named person unless the user used one. Ask, or write around it.
- Anything you add that the user didn't tell you, such as outside context or an inference, goes on a list for them to check when you deliver the post.

Default to 800–1,500 words, unless the user wants something else or the material only supports less. Don't pad a short post to reach the range.

Save the post as `<slug>.md` in the current working directory, unless the user names another location. Use this format:

```markdown
---
title: The headline
meta_description: Under 155 characters, says what happened and to whom
slug: short-hyphenated-slug
---

# The headline

The story...

## At a glance

- **Client:** Name, or "A [industry] firm from [city]"
- **Results:** The metrics
- **Timeline:** ...
- **Team size:** ...
- **Technologies:** ...
```

Leave out any "At a glance" line you have no answer for.

Then, in chat, give the file path and list:
- any `[NEEDS: ...]` placeholders still in the file
- optional details that would make the post stronger
- anything you added for them to check
- anything that needs approval before publishing, such as a named client's quote, logo or figures

Don't paste the whole post back unless asked.

If the user asks for changes, edit the file. If they give a new fact, work it in where it belongs in the story rather than adding it at the end.

## Headlines

Lead with the measured result, using one of these formulas:

| Case type | Formula | Example |
|---|---|---|
| Service client | How [we / our company name] achieved [numerical result with its metric] for [client] | How Northwind Labs Achieved a 40% Rise in Website Visitors for Harbour Hotels |
| Product | How [product name] enabled [audience] to [measured result] they couldn't do before! | How Quillpad Enabled Small Publishers to Ship Issues 3x Faster, Which They Couldn't Do Before! |
| Either, when the result is a percentage | [Gerund] [work] by [result in percentage] for [client] | Cutting Floor Plan Digitization Time by 80% for Arealize |

Pick the formula that reads most naturally, and offer one alternative in chat when a second one fits. Use the real result only. With no number yet, write the headline with a placeholder, such as `How We Achieved [NEEDS: result with metric] for Harlow & Finch`, because a results-led headline with a vague result is worse than an honest gap.

## Result metrics

The result has to include at least one measured result from these categories. Use the examples to prompt the user, choosing the ones that suit the project:

1. **Operational efficiency and productivity:** cutting time by 80%, reducing errors by 23%
2. **Visibility and brand awareness:** increasing website visitors by 40%, ranking in the top 3 on Google search
3. **Growth and revenue:** conversion rate rising from 2% to 3.5%, growing MRR by 8% in a quarter, increasing basket size by $15
4. **Team and employee success:** shortening the recruitment cycle by 10 days, increasing team velocity by 20%

If the user has no measured result at all, say plainly that the post isn't publishable as a case study until they have one, and leave the placeholders in place.

## Client mentions

Always ask whether the client can be named, unless the user has already said.

**If the client is under NDA**, ask for their industry and city, then refer to them as "A [industry] firm from [city]" or "A [industry] company from [city]". Use that wording in the headline too, with "for a [industry] firm from [city]". Refer to the person by role only, such as "the firm's operations director", and attribute quotes the same way. Remove anything else that could identify them, including product names, exact locations and unusual facts: "the only hospice in the city" can identify someone as easily as a name can.

Under NDA, ask before publishing specific figures if they could be traced back to the client.

## Other kinds of story

For an internal project, personal project or nonprofit work, the same core story still applies: someone had a goal, the available options fell short, something unblocked them. Use the gerund headline formula, adjusted to fit ("Cutting Volunteer No-Shows by 66% at Riverside Food Bank"), and ask about consent if the post describes people who were helped.

In client and customer stories, make them the hero and your team the guide. A reader sees themselves in the person with the problem, not in the vendor.
