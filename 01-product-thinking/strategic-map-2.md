# Strategic Discovery Map (Module 1)

## Responses
- **Write one feature from the map that, if an engineer asked “why is this a priority for our 12-week roadmap?”, you honestly could not give a strategic answer for.:** Playful mascot.

I added it to round out the Motivation branch, not because anything points to it. If an engineer asked why it's in the 12 weeks, the honest answer is that I can't give one.

No retention link. Streaks and friend challenges at least have a known mechanism: they create a reason to come back tomorrow. A mascot only helps if it makes people feel something about the app. That's a hypothesis I can't back up.
It's expensive for what it is. Illustration, animation states, and copy for every context all take design time. That time competes with logging speed and reminder quality, which decide whether the app gets used at all.
It depends on features that don't exist yet. A mascot needs something to react to, like streaks, milestones, or missed goals. It can't ship before those do.
- **Write one feature that looks “correct” for the app but has zero strategic weight, you have no idea if it helps the company make money or whether a single user actually asked for it.:** Trends and streaks.

It's the feature every habit app ships, so it looks right on a map. But it's the only one in my feature column with no matching user need. Nobody in the needs column asked for charts or streak counts. I added it because competitors have it.

No user ask. I have no interview, review, or support ticket saying people want trend charts. Streaks might help with the drop-off risk, but that's my guess, and streaks can also backfire. One missed day resets the count and gives people a reason to quit.
No revenue link. The map has no business model at all. I don't know if this app is free, ad-supported, or subscription. So I can't say whether trends are a paywall feature, a retention driver, or just a free extra.
Real cost. It needs data modeling, chart UI, and edge cases like time zones, missed days, and backfilled logs.
- **Compare V3 to your Step 1 baseline. What changed, and is the output objectively better, did the AI get smarter, or did your added PM knowledge (JTBD, effort/impact, retention) force it to be useful?:** Mostly your added PM knowledge. I didn't get smarter. It's the same model, and the difference is in what the prompt constrained.

What changed

Structure. Version 1 was a feature list in a mindmap shape, grouped by what I thought sounded right. Version 3 followed your five branches, so the output now moves from problem to solution to business to risk.
Prioritization. Version 1 had none. Version 3 ranks the features by effort against impact, and the quick-win and avoid-for-now calls are positions an engineer can argue with.
Strategy. Version 1 had no monetization and no named tensions. Version 3 has both, and the three debate flags turn the map into an agenda.
Dropped items. The mascot is gone, and friend challenges moved to "avoid for now". That looks like a response to the weaknesses I admitted when you pushed on versions 1 and 2.

Did the AI get smarter?
No. When you asked me to find the indefensible feature, I found the mascot and the trends-and-streaks gap immediately. So I could see those weaknesses, but I didn't apply that scrutiny to the first map until you forced it. Your prompt made rigor the default.

Is it objectively better?
It's better for a discovery sprint, but "objectively" is too strong:

Same evidence base. The map is still built from common water-app patterns, not user research. Version 3 looks more rigorous, which is a risk: the ranking can pass for analysis when it's my estimate.
Some tensions are generic. The free-versus-paywall and streak-pressure debates apply to almost any habit app. I don't know your company well enough to say which one matters most to you.
The ranking is guesswork. Wearable sync could be a quick win or a nightmare depending on your stack, and I don't know your stack.
- **Key takeaway: how does this prove the PM’s role is to think while the AI’s role is to execute?:** _(not filled in)_
