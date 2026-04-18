# Claude for Small Business

A ready-to-go workspace that turns Claude into a marketing assistant for your small business. It remembers who you are, what you do, who your customers are, and what you have going on — so you stop re-explaining your business every time you ask for help.

Built by [Will Button](https://x.com/0xWillButton) for small business owners who want Claude's help without having to learn marketing-speak.

## What This Does

You talk to Claude like you'd talk to a helpful employee. You say things like:

- "Write a post for my Google Business page about our weekend hours."
- "Help me write a follow-up email to the people I met at the Chamber mixer."
- "I want to send my customers a monthly update. What should go in it?"
- "Come up with some ideas for a summer promotion."

Claude already knows your business because it's read the notes you filled in during setup. So the answers come back sounding like *you*, aimed at *your* customers — not generic advice scraped off the internet.

## Setup

### 1. Download this folder

Download the zip from [willbutton.com](https://willbutton.com) and unzip it somewhere you'll remember. Your Desktop or Documents folder is fine.

### 2. Install the marketing plugin

Open the Claude desktop app, go to **Cowork → Customize → + → Upload plugin**, and select `plugins/small-business-marketing.zip` from this folder.

### 3. Start a Cowork session

Open Cowork and pick this folder as your workspace. Then paste this into Claude:

> I just set up the Claude for Small Business folder. Read START-HERE.md and walk me through the setup.

Claude will first check whether the marketing plugin is installed. If it isn't, Claude will walk you through installing it before anything else — don't worry about getting Step 2 above perfect. Then it'll guide you through filling in the notes about your business, your customers, and what you have going on. Budget about 30–60 minutes the first time. After that, you're done setting up.

## What You Get

Once setup is done, every time you open this folder in Claude, it already knows:

- What your business does and who you serve
- Your customers and what they care about
- Your team (if you have one) and what they handle
- What promotions or events you have going on
- Any phrases or words you want to avoid — or always use

No more typing "I run a small insurance agency in eastern Oregon serving farmers and small business owners…" at the start of every conversation.

## What You Can Ask Claude To Do

The folder comes with a plugin that gives Claude a bunch of marketing skills. You don't have to learn the names — just ask in plain English.

| If you want to… | Just ask Claude… |
|------------------|------------------|
| Get ideas for what to post or write | "What should I post this month?" or "Help me come up with topics my customers would care about." |
| Write a post for Google, Facebook, LinkedIn | "Write a [platform] post about [thing]." |
| Send a newsletter or customer email | "Help me write my monthly customer email." |
| Write a follow-up after meeting someone | "Help me write a follow-up email to [person] — we talked about [topic]." |
| Describe your business or a product better | "Rewrite the 'About' section of my website." or "Help me describe [product/service] for my flyer." |
| Figure out pricing or a special offer | "Help me come up with a pricing plan for [service]." |
| Write an ad | "Write me a Facebook ad for [promotion]." |
| Get more customers to sign up on your website | "My website has [a form/a sign-up]. How do I get more people to fill it out?" |
| Keep the customers you already have | "What can I do to keep customers coming back?" |
| Show up better on Google | "Help me show up better in Google searches for [what you do]." |
| Plan a launch or event | "I'm opening a new [thing]. How should I announce it?" |
| Write a pitch or one-pager | "Help me write a one-page handout for [customer type]." |

Just ask for what you want. Claude figures out which skill to use.

## What's In This Folder

```
.
├── CLAUDE.md                          Your basics — who you are, your team, what's in flight
├── START-HERE.md                      The setup walkthrough (Claude reads this to guide you)
├── TIPS.md                            What I've learned from running this every day
├── .agents/
│   └── product-marketing-context.md   The deep profile of your business Claude uses
├── memory/
│   ├── glossary.md                    Words, nicknames, and acronyms your business uses
│   ├── projects/
│   │   └── example-project.md         Template for things you have going on — sales, events, launches
│   └── context/
│       └── customer-notes.md          What your customers are saying, asking, and complaining about
└── plugins/
    └── small-business-marketing.zip   The marketing skills Claude loads automatically
```

## Keeping It Useful Over Time

See [TIPS.md](TIPS.md) for what I've learned — how to make Claude actually smart about your business, what to update and when, and the mistakes that cost me time.

## What You Need

- The Claude desktop app with Cowork turned on
- A Claude Pro or Team subscription

## Credit

The marketing plugin inside this folder is built on [Corey Haines' Marketing Skills](https://github.com/coreyhaines31/marketingskills), packaged to work with Cowork. Go give him a star.

## License

MIT — use it however you want.
