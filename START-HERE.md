# Start Here

This walks you through setting up the folder from scratch. Budget 30–60 minutes the first time. After that, you're only touching files when something real changes — a new employee, a new promotion, a big event.

You don't have to do this alone. Claude can walk you through every step. When you see a prompt in quotes, just type it into Claude and let it take over.

## Step 1: Install the Plugin

Before you fill in any details, install the marketing plugin so Claude has the right skills ready.

**Not sure if it's installed?** Tell Claude:

> "Is the marketing plugin installed?"

Claude will check and tell you yes or no. If not, it'll walk you through it right there.

**To install it yourself:**

1. Open the Claude desktop app
2. Go to **Cowork → Customize → + → Upload plugin**
3. Pick `plugins/small-business-marketing.zip` from this folder
4. Close this Cowork session and reopen it with this folder selected
5. Tell Claude "I installed the plugin — let's keep going" and it'll verify

## Step 2: Tell Claude About Your Business

This is the most important step. You're going to tell Claude who you are and who you serve. Everything else in this folder builds on this.

In your Cowork session, tell Claude:

> "Let's set up my business profile."

Claude will ask you questions — one or two at a time — about:

- What your business does
- Who your customers are
- What problems you solve for them
- Who else does what you do (your competition)
- What makes you different
- What your customers worry about before they buy
- How you like your marketing to sound (friendly? serious? funny?)
- The proof you're good at this (reviews, regulars, awards, case studies)
- What you want all this marketing to actually do

Answer honestly, not the way you think a marketing brochure should sound. Claude will save the answers in `.agents/product-marketing-context.md`. If you want to change something later, open that file or just tell Claude.

**If you run more than one business** (your main business plus a side thing, or multiple brands), the file can hold profiles for each. Just tell Claude "I have a second business to add."

## Step 3: Fill in CLAUDE.md

Open `CLAUDE.md`. This is the file Claude reads first every time you start a session — so fill it in carefully.

**You:** Your name, what you do, your business, your town, the main email you use. This is so Claude knows who it's talking to.

**People:** Everyone who works with you — employees, family, contractors, a bookkeeper, your partner. Names, nicknames, what they handle. This way you can say "Mike's running the booth Saturday" and Claude knows who Mike is.

**Words and shorthand:** Any abbreviations or words that mean something specific in your business. If you always call Monday's bread special "the MBS," put that in here.

**What's in flight:** Promotions, events, new products, renovations — anything that has a start, an end, or is ongoing. You'll have a more detailed file in `memory/projects/` for each one, but this gives Claude the overview.

**Auto-reminders:** These are instructions that tell Claude *when* to pull in extra details. For example: "When writing about the summer festival, check `memory/projects/summer-festival.md` first." This keeps Claude from writing something that contradicts your plans — like posting about a promotion before it starts, or getting a price wrong.

**How you like to communicate:** Direct or friendly? Want small talk or skip to the point? Put it here and Claude will match it.

## Step 4: Fill in the Glossary

Open `memory/glossary.md` and fill in:

- **Acronyms:** Every abbreviation you use. Include what it actually means and when it comes up.
- **Your shorthand:** Words you use that would confuse an outsider. If you call your best customers "the regulars," say so.
- **Nicknames:** Who's Sam? Who's Big J? Match casual names to full names and roles.
- **People you work with a lot:** Key vendors, partners, neighboring businesses. Enough detail that Claude can mention them correctly.

The payoff is that you can talk to Claude the way you'd talk to your spouse or your shift manager. Shorthand, first names, inside jokes — it just works.

## Step 5: Set Up Project Files

For each active promotion, event, or push, create a file in `memory/projects/`. There's a template at `example-project.md` — copy it and fill it in.

The most important section is **What to say (and what not to say)**. Fill in:

- What's safe to post about publicly right now
- What's not announced yet, and when it will be
- Who should say what — you? your staff? partners?
- Prices, dates, or details that have to be exactly right
- Common pushback from customers and how to handle it

This section saves you from a bad post. A couple of minutes writing "don't mention the new price until July 1" can save you an awkward customer conversation or a bad Google review.

## Step 6: Start a Customer Notes File

Open `memory/context/customer-notes.md` and write down:

- What customers have been asking about lately
- What they complain about
- What they want that you don't offer
- What's happening in your town or industry that affects them
- Who else they're buying from and why

Update this file whenever something notable happens — after a busy weekend, after a customer leaves a review, after you hear something at the coffee shop. Claude uses it to keep your content tied to what's actually going on — not generic seasonal advice.

## Step 7: Check That It Works

Start a fresh Cowork session with the folder selected. Try these to make sure everything's wired up:

1. **Shorthand test.** Use a nickname or acronym from your glossary in a request. Claude should understand without asking.
2. **Guardrails test.** Ask Claude to write a post about a promotion that has restrictions. It should respect what you said about what not to say.
3. **Context test.** Ask for "ideas for posts this month." Claude should reference your customers, your competition, and what's been happening — not generic tips.
4. **Skill test.** Ask Claude to "help me write a follow-up email" or "help me show up better on Google." The right skill should load automatically.

If something fails, check that your files saved and that you picked this folder as the Cowork workspace.

## Keeping It Up to Date

This isn't set-it-and-forget-it. The more current your notes, the more useful Claude gets.

**Update often:**
- `memory/context/customer-notes.md` — after anything noteworthy happens with customers
- `memory/projects/*.md` — when a promotion or event starts, ends, or changes
- The "What's in flight" table in `CLAUDE.md` — when projects start or wrap up

**Update now and then:**
- `.agents/product-marketing-context.md` — when your offerings change, or you decide to go after a new kind of customer
- `memory/glossary.md` — when new people, partners, or terms enter the picture

**Update rarely:**
- Your preferences in `CLAUDE.md` — once it's right, it stays right
- The file structure itself — the structure works; only the content changes
