---
title: Rewriting everything I have ever built in Rust, so I can rewrite it again in Rattle
date: 2026-12-19
tags: 
- against-entropy
---


I've been waiting for something like
[Rattle](https://github.com/anthropics/rattle)
to drop, and I even suspected one of the big 3 labs
would be first to the punch, but I'm still surprised
we are getting it now and not 3 months later.

Rattle is basically 
just like Rust, only moreso. 
It lets you attach mathematically-provable promises 
to your code, and then prove that those promises hold 
all the way down to the raw x86-64 machine bytes 
your computer actually runs.
The Anthropic release is explicitly not 
production-ready yet, but my bet is that **it will be, soon**.
Why do I think that? Mostly because my gut says
"it will be, in about a year" and that means I haven't
truly internalized the lesson yet to just divide all my estimates
by 10 when you know something is being driven that hard
by the underlying programs.

I manage a lot of code in my day to day life, both
personally and professionally. 
[My Github profile](https://github.com/hiAndrewQuinn?tab=repositories&q=&type=&language=&sort=stargazers)
is a *tiny* fraction of that total output; most of what I run
in practice these days is on my fledgling homelab, really
just a TrueNAS and a Mac mini cosplaying a real server.
And ever since the models came out, I've been debating with
myself: Is now the right time to start rewriting everything?
Into what? With what guardrails, what parameters?

I think Rattle more or less answers the question for me.
