# Recurring mistakes

Mistakes agents have made on this project. Open a cited session with `meridian session log cN`. Delete an entry once a fix for it lands.

## A remark by the owner is recorded as a decision

The owner thinks aloud, picks an option with a doubt attached, or asks a question. An agent writes it down as decided, tidies the quote, and drops the doubt. Later agents cite the record, refuse to change course, or build on it.

**What to check instead:** before you write "the owner decided", find the exact words. Keep "maybe", "I guess", "for now" and question marks. Say whether he said it plainly, picked an option an agent wrote, leaned, or only asked, and keep your own conclusions apart from his words. A choice he made can still change.

**Seen:**
- He complained about it on 2026-11-10 (`~/.claude/history.jsonl`, line 48828), and on 2026-11-15 (line 50647) asked that decided things be treated as open to change.
- 2026-12-10 to 12-30, `decisions.md` and `AGENTS.md` of the work item `rust-rewrite` (`c22243`, `c23993`, `c24574`, `c25022`): a draft goal listed as settled, quotes tightened, agents' designs listed as his decisions, and a question about a default recorded as the default.

**Possible fix, not approved by the owner, so don't start it:** every entry in a work item's decision log says how firm his statement was and links the turn it came from.
