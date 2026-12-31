# Addictive Storytelling

A skill for Claude that rewrites a flat script so people want to know how it ends.

Give it a script, voiceover, caption or story you already have. It rebuilds it in four steps:

1. **Stakes:** someone to root for, something they could lose, and a deadline.
2. **Big question:** one clear question the viewer needs answered.
3. **Head fake:** they expect A, then find out B is what really happened.
4. **Re-hook:** when one question closes, another one opens.

It is told to work only from your real facts. If something is missing, it asks you instead of making it up.

## Example

*(A made-up story.)*

**Before**

> I run a small bakery. Last year we had a big wedding order. The oven broke but we managed to finish it.

**After** (once it had asked how long they had, what they could lose, and how they finished)

> Nine hours before a wedding, my only oven died. I'd already spent their deposit on rent.
> That money was gone. And no oven means no cake.
> There was an oven down the road. It belonged to my rival.
> They lent me their oven.
> The cake made it. But that wasn't the last time I baked in their kitchen.
> Today, we share one.

## Install (Claude Code)

```bash
git clone https://github.com/AIClubVSA/addictive-storytelling ~/.claude/skills/addictive-storytelling
```

Start a new Claude Code session afterwards.

## Use it

Type `/addictive-storytelling` and paste your script, or just ask:

> This script is boring. Make people want to watch to the end.

You get back the rewritten script with each step marked, what changed, and a list of any facts it still needs from you.

## Credit

The four-step method comes from [a reel by @addictive.storytelling](https://www.instagram.com/reel/Dg-T_nhon82/), described here in different words. This is an independent project and isn't affiliated with that creator or with Anthropic.

## License

[MIT](LICENSE)
