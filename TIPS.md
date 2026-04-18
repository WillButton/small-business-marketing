# Tips & Lessons Learned

What I've learned running this setup daily for my own business and for others. These are patterns from real use, not theory.

## The Notes System

**Auto-reminders are the secret weapon.** The auto-reminders section in `CLAUDE.md` is what turns your notes from passive documentation into something Claude actually uses. Without them, Claude has the info but doesn't know when to look at it. With them, Claude automatically pulls in your promotion notes when you ask for a post about the sale — without you having to remind it.

**"What to say and what not to say" prevents embarrassing posts.** If there's one section to get right, it's the *What to say (and what not to say)* section in each project file. Write down what can't be said yet, what's not announced, what needs a caveat, and which channel each thing belongs on. Claude will respect those rules in everything it writes. The five minutes you spend writing "don't announce the new price until July 1" will save you from the social post you can't un-send.

**Use the glossary aggressively.** Every abbreviation, nickname, and internal word should go in the glossary. The payoff is that you can talk to Claude the way you talk to your staff. If you find yourself having to explain a term to Claude, that's a glossary entry you're missing.

**Customer notes go stale fast.** Update `memory/context/customer-notes.md` whenever something happens with customers — after a busy weekend, after a bad review, after a conversation at the counter. Old customer notes are worse than none, because Claude will write content responding to last month's concerns instead of today's.

## Working with the Marketing Skills

**You don't need to know the skill names.** Just say what you want in plain English and the right skill activates on its own. "Help me write a follow-up email" triggers one skill. "What should I post this month?" triggers another. Write the way you'd ask a friend.

**The business profile is the foundation.** Every skill reads `.agents/product-marketing-context.md` before it helps you. If that file is thin, every answer will be thin. Spend real time on that first setup — a thorough, honest business profile is the single highest-leverage thing you can do.

**Fill in the profile by talking, not by staring.** Don't try to fill in the template by staring at blank fields. Tell Claude "let's set up my business profile" and let it ask you questions one or two at a time. You'll end up with better, more honest answers than if you try to write marketing-brochure copy about yourself from scratch.

**Skills build on each other.** After Claude helps you figure out what to post about this month, you can say "now write the first post" and it carries the thinking forward. You don't have to re-explain things within the same session.

## Writing Content

**Give Claude the *why*, not just the *what*.** "Write a post about our grand reopening" gets you a generic post. "Our regulars felt pushed out during the renovation — I want them to feel welcomed back without making a big deal about it" gets you something real. Claude's output is better when it understands what you're actually trying to do.

**Use the "What Holds People Back" section.** That section in your business profile isn't just for sales — it's how Claude learns to address skepticism inside the content. If customers always ask "are you more expensive than the big chain?", write down the honest answer. Claude will weave that answer into posts so you're not answering it for the hundredth time.

**Running more than one business works.** If you have a main business and a side thing, the profile can hold both. Claude tracks which voice, which customers, and which rules apply to which one. Just say which business you're working on when you start.

**Say who you're NOT for.** One of the most useful things you can write in your profile is who you don't want as a customer. If you serve families and not the Saturday-night party crowd, say so. Claude adjusts the tone and examples accordingly, and you stop getting content aimed at customers you don't want.

## Workflow Patterns

**Check notes at the start of a session.** When you start a new Cowork session, Claude automatically reads `CLAUDE.md`. But if you've updated other files since last time, say "check the latest customer notes" or "review the summer sale project file" to make sure it's current.

**Batch similar work.** Content is faster when you're in the same headspace. Do all your social posts in one session, all your emails in another. Claude's thinking carries forward inside a session, so the second post benefits from what you did on the first.

**Let Claude maintain your notes.** After a long day or a customer call, tell Claude "update customer-notes.md with these notes: [paste whatever you scribbled]." Claude will clean it up and put it where it belongs. You don't have to maintain these files by hand.

**Don't over-template.** The files are starting points. If a section doesn't apply to your business, delete it. If you need a section that's not there, add it. The structure serves you, not the other way around.

## Common Mistakes

**Skipping the business profile.** Every downstream answer suffers. The difference between "Claude with context" and "Claude without context" is night and day. Don't skip the setup, don't rush it.

**Letting project files go stale.** A file with outdated "what not to say" rules is actively dangerous. If the promotion ends, the announcement goes public, or the plan changes — update the file. If you don't have time, at least tell Claude at the start of the session what's different.

**Vague auto-reminders.** "Read the project file when relevant" is useless. "When writing about the summer sale, read `memory/projects/summer-sale.md` for dates, what not to say, and how to handle refunds" is useful. Be specific about what triggers the reminder and what Claude should look for.

**Treating this as one-and-done.** The initial setup gets you 70% of the value. The other 30% comes from keeping the notes current. Customers change, seasons change, your competition changes. The system is only as good as what's in it.
