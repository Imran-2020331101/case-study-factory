# Case Study Factory

A Claude skill that interviews you about a client project or customer win, then writes it up as a story-driven case study blog post with a results-led headline.

Most case studies come out thin because the input is thin. "We built them an app and they were happy" can only become filler. This skill does the interview first. It asks short rounds of questions, digs into vague answers until it finds a real number, then writes a post that a reader will finish and believe.

## What it does

1. **Checks what's missing.** It reads your notes, transcripts or files and asks only about the gaps.
2. **Interviews in short rounds.** Each round has 3–4 questions. Vague answers such as "huge improvement" get follow-ups such as "from what to what, over how long?"
3. **Confirms a story brief.** It plays the story back so you can correct it before any writing happens.
4. **Lets you pick a voice.** Choose first-person team, journalistic feature, personal essay, or the customer's own telling. Each option comes with a sample opening line written from your story.
5. **Writes and saves the post.** You get a Markdown file with frontmatter (title, meta description, slug) and an "At a glance" facts box.

Every post follows one core story:

> **[Person] at [company]** was trying to **[goal]** right now because **[reason]**. The **options** they had weren't good enough. So we offered **[service or product]**, which unblocked them, and they were able to **[do the goal]**, shown by **[a measured result]**.

### Ground rules the skill follows

- It never invents numbers, quotes, names or dates. A missing fact becomes a visible `[NEEDS: ...]` placeholder.
- Headlines lead with the measured result, such as "Cutting Floor Plan Digitization Time by 80% for …".
- It handles NDA clients: the client becomes "A [industry] firm from [city]", the person is named by role only, and identifying details are removed.
- It avoids "Challenge / Solution / Results" headings, buzzwords and common machine-written patterns.
- Say "just write it" at any point to skip the remaining questions.

## Install

### Claude Code

Clone the repo into your skills folder:

```bash
git clone https://github.com/Imran-2020331101/case-study-factory.git ~/.claude/skills/case-study-factory
```

To install it for one project only, clone it into that project's `.claude/skills/case-study-factory` folder instead.

### Claude apps

Zip the folder and upload it where you manage custom skills in Claude's settings.

## Use

Type `/case-study-factory` in Claude Code, or just ask for what you want:

- "Write a case study about the booking system we rebuilt for a dental clinic"
- "Turn these call notes into a customer story for our blog"
- "Can you write a blog post about how we helped Acme cut their dispatch errors?"

Attach whatever you have, such as notes, call transcripts or feature lists, and the skill will ask only for what's missing.

## What's in the repo

```
case-study-factory/
├── SKILL.md                  # The skill: workflow, interview, headline formulas, rules
├── references/
│   └── story-craft.md        # How to shape the story and write like a person
└── evals/                    # Test cases, each with a prompt and grader assertions
    ├── thin-request-starts-interview/
    ├── product-asks-only-whats-missing/
    ├── voice-choice-uses-real-details/
    ├── gappy-notes-just-write-it/
    └── nda-client-writes-full-post/
```

### Evals

Each folder under `evals/` is one test case. It has a `prompt.md` (what the user says), a `case.yaml` (the expected outcome) and `graders/` (the assertions an LLM grader checks):

| Case | What it checks |
|---|---|
| `thin-request-starts-interview` | A vague request starts an interview (3–4 questions, including NDA) instead of a draft |
| `product-asks-only-whats-missing` | Detailed notes get follow-up questions only about the gaps |
| `voice-choice-uses-real-details` | The voice options use real details from the story in their sample openings |
| `gappy-notes-just-write-it` | "Just write it" produces a post with honest placeholders and no invented quotes |
| `nda-client-writes-full-post` | An NDA client is anonymised correctly and the post follows the story order |

## Credits

This skill is based on Rob Snyder's work on product-market fit. He wrote *The Power of Pull* and writes the newsletter [*The Path to Product-Market Fit*](https://howtogrow.substack.com).

- The core story sentence follows his **PULL** framework: **P**roject (what they were trying to do), **U**navoidable (why it had to happen now), **L**ist of options (what they considered) and **L**imitations (why those options fell short).
- The name borrows his idea of a "case study factory": a business repeats one proven customer case study again and again.

More from Rob Snyder:
- [An 86-minute guide to finding PMF](https://www.lennysnewsletter.com/p/an-86-minute-guide-to-finding-pmf), on Lenny's Podcast
- [Deep Dive: The Path to PMF](https://howtogrow.substack.com/p/deep-dive-the-path-to-pmf)

## License

[MIT](LICENSE). This covers the skill files only, not Rob Snyder's frameworks or writing.
