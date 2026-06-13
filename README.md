# the dæmon stays home

> Why a genuinely useful AI companion has to run on hardware you own

Problem: an AI companion is useful in direct proportion to how much of your life it can see — and everything that makes it useful is exactly the stuff you'd least want sitting on someone else's server.

A scheduling assistant that can't read your calendar is a toy. One that can't see your inbox can't tell you the meeting moved. One that doesn't know where you are can't tell you to leave now to make it. One that doesn't remember the thing you were dreading last Tuesday isn't a companion — it's a search box with a name.

So to be worth having, it needs your mail, your location, who matters to you, your moods, the half-formed 2am stuff. Which is, more or less exactly, the list of things you'd never hand to a stranger. Usefulness and exposure aren't two dials you can set independently. They're the *same dial*. You can't turn one up without turning the other up with it.

This is the bit the industry would rather you didn't dwell on.

## "send it all to us and trust us" is not a security model

The going deal is: pipe your whole life to a company's servers, and trust the company. Read the privacy policy. Note the SOC 2 badge. Feel better.

The trouble isn't that any particular company is run by cartoon villains. It's that *the arrangement itself* is the vulnerability, and it stays one no matter how decent the custodian is on the day you sign up. Servers get breached. Policies get rewritten. Companies get bought by other companies with different appetites. Subpoenas show up. The corpus that's "only used to improve your experience" this year is training data next year. And the most well-meaning custodian on earth still can't defend your data against a future version of itself you never agreed to.

The only data that's safe from misuse is the data that was never handed over. When the asset is the contents of your head, "trust us" isn't reassurance. It's the absence of a plan.

## the fix isn't a dumber companion

The reflex is to share less. Redact. Give the assistant less to work with. But that just walks you back down the usefulness dial — it's a retreat dressed up as caution.

The actual fix is to move *where the intimate work happens*. The model that reads your life runs on hardware you own, inside a harness you control, and never ships any part of you off to someone else's computer. This used to be a grim compromise. It isn't any more. A quantised Gemma on Apple Silicon via MLX is genuinely good enough to be a daily companion. Speech-to-text and text-to-speech run on-device too, which means even your *voice* — about the most identifying signal you produce — never leaves the machine. Memory lives in a local store on your own disk. The whole intimate loop closes inside the house.

That's the resolution of the paradox up top. Intimacy is only dangerous when it travels. Keep it stationary and the danger stays put with it. You get the companion that knows everything *and* you keep the thing it knows under your own roof.

## cloud isn't the enemy. unaccountable custody is.

This isn't local-purity for its own sake, and flatly refusing to ever touch a cloud model would be its own kind of daft. Frontier models are brilliant at precisely the things that have nothing to do with you — general questions, searching the open web, summarising a public article, explaining something. Sending *"is there a train strike in Sheffield this week"* off to Gemini gives away nothing about who's asking.

So the line gets drawn by **sensitivity of data**, not by snobbery about where the smart model lives:

- Anything that touches your actual life — messages, memory, location, relationships, moods — stays local. No exceptions.
- Anything impersonal and public-facing — a search, a fact, a translation, a bit of general reasoning with no private payload — can go to a cloud model when it's the better tool for it.

The harness is the thing that *enforces* that line. It's the trust boundary. Its whole job is to decide, per action, what has to stay home and what's safe to send out, to scrub anything personal out of an outbound request before it goes, and to do it where you can see it and change it. The harness isn't plumbing. It's the part that actually means anything.

## the honest bit

A piece that pretends the principled path is also the free path isn't worth posting. Local-first is harder. The on-device model is smaller and sometimes slower than the frontier one. Phones throttle under sustained inference, and a long session running a model next to ARKit and a renderer will get warm and watch its battery drop. There will be times I have to say *that's beyond what this device can do today* — and mean it, rather than quietly shipping your data off so the limitation goes away.

And the line itself — the one I drew so cleanly above, between *personal* and *impersonal* — is the hardest thing in here to actually build. It looks obvious in a blog post and dissolves the moment you start writing the code that has to enforce it. *Is there a train strike in Sheffield this week* already tells a stranger that someone's in Sheffield and cares about the trains. Where does a query stop being a fact and start being a fingerprint? The harness has to make that call on every single request, mechanically, with no human in the loop — and when it gets it wrong it fails quietly, in the direction that leaks. That's the genuinely unsolved part. Not the model. Not the thermals. The judgement about which side of the line a thing falls on, made thousands of times a day by software, on your behalf, and getting it right every time.

I think that's a cost worth paying every single time, because the alternative isn't cheaper. It's just deferred, and the bill lands on you, later, in a currency you never agreed to spend.

## what I'm actually building

A companion that knows you the way a dæmon knows its person, and is, like a dæmon, *yours*. Not licensed to you. Not a sensor pointed at your life on someone else's behalf. A thing you can tell the truth to, because the truth has nowhere else to go.

The dæmon stays home. That's the whole point of it.

— *More on the harness and the local/cloud split in a follow-up.*
