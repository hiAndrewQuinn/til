---
title: Rewriting everything I have ever built in Rust, so I can rewrite it again in Rattle
date: 2026-12-19
tags:
- against-entropy
- software-dev
- econ-flavored
- heuristics
- llm
- rust
- formal-verification
---

{{< outline >}}

> Beware of bugs in the above code; I have only proved it correct, not tried it.
>
> — [Donald Knuth](https://www-cs-faculty.stanford.edu/~knuth/faq.html)

Quick! While Knuth has the [indefinite pessimists](https://www.lesswrong.com/posts/tdCM2fHpoCmypqkqP/zero-to-one-a-minimum-viable-review) distracted,
let's be earnest about how cool this is.

Proving that a program is correct used to be absurdly expensive.
It is suddenly getting cheap, and that changes what I want to build,
and what I want to build it in.

## You can prove a program correct

<span data-o="Start with testing"></span>Most software *should* be tested.[^tested]
<span data-o3="Try it and see"></span>The simplest way is to think up some situations your program might end up in,
try them, and check that nothing goes wrong.
<span data-o3="Let a program do the checking"></span>Do that for a while and you realize you can write a *second* program,
which runs all of those checks for you and only speaks up when something breaks.
Those are called unit tests.

<span data-o="Nobody thinks of everything"></span>Then you realize it's pretty hard to come up with every situation yourself.
So we've invented a bunch of ways to get more, and weirder, situations for free:

- <span data-o3="Fuzzing"></span>**[Fuzzing](https://google.github.io/oss-fuzz/)** throws endless random garbage at your program to see if it falls over.
- <span data-o3="Property-based testing"></span>**[Property-based testing](https://hypothesis.works/)** lets you state a rule, like "sorting a list never changes its length", and then hunts for an example that breaks it.
- <span data-o3="Mutation testing"></span>**[Mutation testing](https://homes.cs.washington.edu/~rjust/publ/mutation_testing_practices_icse_2021.pdf)** breaks your program on purpose, to see if your tests even notice.

<span data-o3="They really do help"></span>These are all pretty helpful, and the research is broadly in favor of them.[^testing-research]
<span data-o4="But they can still miss things"></span>But they all share one weakness: they can only ever tell you about the situations they tried.

<span data-o="A proof covers every case"></span>The holy grail is to cover *every* situation at once,
<span data-o3="Like the angles of a triangle"></span>the same way you don't need to measure every triangle to know that the angles add up to 180 degrees.
<span data-o3="This is formal verification"></span>That takes a mathematical proof, and doing it to software is called **formal verification**.

<span data-o="Even simple code hides bugs"></span>Does anybody need that? Well, take
[binary search](/posts/binary-search-isn-t-about-search/),
which is how you look up a name in a phone book: open it in the middle,
throw away the wrong half, repeat. <span data-o3="Binary search is 20 lines"></span>It fits in {{< z `20` `\begin{aligned} & 17 \text{ lines in Java's version} \\ & \approx 20 \end{aligned}` >}} lines of code.
<span data-o4="Java's had a bug for nine years"></span>The version which shipped with Java
[had a bug in it](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/)
for {{< z `nine years` `\begin{aligned} & \text{Its author says "nine years or so",} \\ & \text{so this one came pre-rounded.} \end{aligned}` >}} before anybody noticed.

<span data-o3="It wasn't a one-off"></span>That wasn't an isolated incident, either. Programmers are remarkably bad at this:

- <span data-o4="Most professionals get it wrong"></span>Jon Bentley gave binary search to professional programmers as an exercise, and [after several hours](https://en.wikipedia.org/wiki/Binary_search#Implementation_issues), {{< z `90%` `\begin{aligned} & \text{Bentley's own figure: "ninety percent"} \end{aligned}` >}} of them still hadn't got it right.
- <span data-o4="So do most textbooks"></span>In 1988, Richard Pattis checked the version printed in 20 textbooks. [Only 5 of them were correct](https://dl.acm.org/doi/10.1145/52965.53012).
- <span data-o4="Even the proven one had a bug"></span>Bentley then published a version of his own, with a proof. It had [the very same bug as Java's](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/), because the proof was done by hand, and quietly assumed that numbers never get too big for the computer.

<span data-o="So why isn't everything proven?"></span>So why don't we just prove everything? <span data-o3="Price"></span>Price.

## Proof has been absurdly expensive

<span data-o="seL4: 20 years of work"></span>The most famous example is
[seL4](https://sel4.systems/), a microkernel, which is the small piece of software
at the very heart of an operating system.
<span data-o3="Only 9,000 lines of code"></span>It is {{< z `9,000` `\begin{aligned} & 8{,}700 \text{ lines of C} \\ & \approx 9{,}000 \end{aligned}` >}} lines of code.
<span data-o3="200,000 lines of proof"></span>Proving it correct took {{< z `20` `\begin{aligned} & 9 \text{ years of frameworks and tools} \\ & +\; 11 \text{ years of seL4-specific proof} \\ & = 20 \end{aligned}` >}} person-years
and {{< z `200,000` `\begin{aligned} & \text{The seL4 team's own rounded figure} \end{aligned}` >}} lines of proof,
<span data-o4="20 lines of proof per line"></span>which works out to {{< z `20` `\begin{aligned} & \frac{200{,}000 \text{ lines of proof}}{8{,}700 \text{ lines of C}} = 22.99 \\ & \approx 20 \end{aligned}` >}} lines of proof for every line of code.

<span data-o="$400 per line today"></span>What would that cost today? <span data-o3="A developer costs $200,000 a year"></span>Take the
[median software developer in the United States](https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm),
add [everything an employer pays on top of wages](https://www.bls.gov/news.release/pdf/ecec.pdf),
and you get {{< z `$200,000` `\begin{aligned} & \frac{\$135{,}980 \text{ median wage}}{0.70 \text{ wage share of total cost}} = \$194{,}257 \\ & \approx \$200{,}000 \end{aligned}` >}} a year.
<span data-o4="Twenty years is $4 million"></span>{{< z `Twenty` `\begin{aligned} & 9 \text{ years of frameworks and tools} \\ & +\; 11 \text{ years of seL4-specific proof} \\ & = 20 \end{aligned}` >}} of those years is {{< z `$4 million` `\begin{aligned} & 20 \text{ years} \times \$194{,}257 = \$3{,}885{,}143 \\ & \approx \$4{,}000{,}000 \end{aligned}` >}}. <span data-o4="Spread over 9,000 lines"></span>Spread that over {{< z `9,000` `\begin{aligned} & 8{,}700 \text{ lines of C} \\ & \approx 9{,}000 \end{aligned}` >}} lines, and it's
**{{< z `$400` `\begin{aligned} & \frac{\$3{,}885{,}143}{8{,}700 \text{ lines}} = \$446.57 \\ & \approx \$400 \end{aligned}` >}} per line of code!**[^1]

<span data-o="And that's if they work for love"></span>That assumes the median developer can do the job at all, which is very dubious!
Most of us can't even write a perfect binary search.
<span data-o3="The team was anything but median"></span>The [13 people who wrote the seL4 paper](https://www.trustworthy.systems/publications/nicta_full_text/1852.pdf)
were specialists from research labs and universities, and people like that have other options.
So let's imagine a world where nobody does anything for any reason except
to squeeze the most money out of their skills, and see what we'd have to pay to keep them.

- <span data-o3="Outbid a trading firm: $7,000 per line"></span>Jane Street, a trading firm which loves mathematically minded programmers, [paid its people](https://finance.yahoo.com/markets/stocks/articles/jane-street-pays-9-38-162520429.html) {{< z `$3 million` `\begin{aligned} & \$2{,}680{,}000 \text{ average pay in 2025} \\ & \approx \$3{,}000{,}000 \end{aligned}` >}} each in 2025. Match that, and we're at {{< z `$7,000` `\begin{aligned} & \frac{20 \text{ years} \times \$3{,}000{,}000}{9{,}000 \text{ lines}} = \$6{,}667 \\ & \approx \$7{,}000 \\ & \text{Unrounded: } \frac{20 \times \$2{,}680{,}000}{8{,}700} = \$6{,}161 \end{aligned}` >}} per line.
- <span data-o3="Outbid Meta: $100,000 per line"></span>Meta [reportedly offered](https://en.wikipedia.org/wiki/Matt_Deitke) one 24-year-old AI researcher {{< z `$60 million` `\begin{aligned} & \frac{\$250{,}000{,}000}{4 \text{ years}} = \$62{,}500{,}000 \\ & \approx \$60{,}000{,}000 \end{aligned}` >}} a year. Match *that*, and it's **{{< z `$100,000` `\begin{aligned} & \frac{20 \text{ years} \times \$60{,}000{,}000}{9{,}000 \text{ lines}} = \$133{,}333 \\ & \approx \$100{,}000 \\ & \text{Unrounded: } \frac{20 \times \$62{,}500{,}000}{8{,}700} = \$143{,}678 \end{aligned}` >}} per line**, and {{< z `$1 billion` `\begin{aligned} & 20 \text{ years} \times \$60{,}000{,}000 = \$1{,}200{,}000{,}000 \\ & \approx \$1{,}000{,}000{,}000 \end{aligned}` >}} for the whole thing.[^ceiling]

<span data-o3="The true price is in between"></span>So the honest price of producing something like seL4 is somewhere between {{< z `$400` `\begin{aligned} & \frac{\$3{,}885{,}143}{8{,}700 \text{ lines}} = \$446.57 \\ & \approx \$400 \end{aligned}` >}} and {{< z `$100,000` `\begin{aligned} & \frac{20 \times \$62{,}500{,}000}{8{,}700 \text{ lines}} = \$143{,}678 \\ & \approx \$100{,}000 \end{aligned}` >}} per line,
depending on how much of it you think was a labor of love,
or an obsession none of our Ocean's Thirteen could break free from,
or a codependent relationship with a platonic ideal of truth.

<span data-o="Nobody pays that for a to-do app"></span>Nobody pays that for a to-do app.

## LLMs are making it cheap

<span data-o="A bad proof just fails the check"></span>Proofs turn out to be an unusually good job for an LLM (Large Language Model),
the kind of AI behind Claude and ChatGPT.
<span data-o3="LLMs make things up"></span>LLMs are famous for making things up, but a made-up proof doesn't get very far:
<span data-o4="But a checker catches it"></span>another program checks every single step, the proof fails, <span data-o4="And the model tries again"></span>and the model gets to try again.
<span data-o3="Trust the checker, not the LLM"></span>You don't have to trust the LLM. You only have to trust the checker,
<span data-o4="But ask for the right thing"></span>and to make sure you asked for the right thing in the first place.

<span data-o="OpenSSL: 40 cents per line"></span>So what does it cost now? OpenSSL is the library that keeps
a huge share of the Internet's traffic private.
<span data-o3="$200,000 to prove it can't crash"></span>Theorem, a company which does this for a living,
[estimated on September 29th](https://theorem.dev/blog/verified-software-stack/)
that proving OpenSSL can never crash[^crash] would cost
{{< z `$200,000` `\begin{aligned} & \$220{,}000 \text{ (Theorem's estimate)} \\ & \approx \$200{,}000 \end{aligned}` >}} in model time.
<span data-o4="Spread over 500,000 lines"></span>By my count that covers {{< z `500,000` `\begin{aligned} & 262{,}977 + 86{,}639 + 67{,}737 + 37{,}387 \\ & = 454{,}740 \text{ lines of C} \\ & \approx 500{,}000 \end{aligned}` >}} lines of code,
so it's **{{< z `40 cents` `\begin{aligned} & \frac{\$200{,}000}{500{,}000 \text{ lines}} = \$0.40 \\ & \text{Unrounded: } \frac{\$220{,}000}{454{,}740} = \$0.48 \end{aligned}` >}} per line**.[^2]
<span data-o3="A thousand times cheaper"></span>From {{< z `$400` `\begin{aligned} & \frac{\$3{,}885{,}143}{8{,}700 \text{ lines}} = \$446.57 \\ & \approx \$400 \end{aligned}` >}} down to {{< z `40 cents` `\begin{aligned} & \frac{\$200{,}000}{500{,}000 \text{ lines}} = \$0.40 \\ & \text{Unrounded: } \frac{\$220{,}000}{454{,}740} = \$0.48 \end{aligned}` >}} is **{{< z `a thousand times` `\begin{aligned} & \frac{\$400}{\$0.40} = 1{,}000 \\ & \text{Unrounded: } \frac{\$446.57}{\$0.4838} = 923 \end{aligned}` >}} cheaper**.

<span data-o3="Caveat: a weaker promise"></span>That comparison isn't entirely fair, and the difference matters.
"It never crashes" is a much weaker promise than the one seL4 makes, which is
<span data-o4="seL4 promises much more"></span>"it does exactly what the specification says, and nothing else".
<span data-o4="Still well worth having"></span>Still, "can't crash, no matter what you feed it" is a promise that most of the
code ever written would love to be able to make.

<span data-o="And it's still falling"></span>And that price is already out of date.
<span data-o3="40x faster since May"></span>On Theorem's own benchmark, the fastest model in December works through proofs
{{< z `40 times` `\begin{aligned} & \frac{4.76 \text{ KB per hour (December)}}{0.12 \text{ KB per hour (May)}} = 39.7 \\ & \approx 40 \end{aligned}` >}} faster than the fastest model did in May,
and {{< z `10 times` `\begin{aligned} & \frac{4.76 \text{ KB per hour (December)}}{0.5 \text{ KB per hour (their estimate)}} = 9.52 \\ & \approx 10 \end{aligned}` >}} faster than the speed their September estimate was based on.
<span data-o3="So OpenSSL is now 4 cents per line"></span>If an hour of model time still costs the same,[^model-hour] proving OpenSSL now costs {{< z `$20,000` `\begin{aligned} & \frac{\$200{,}000}{10} = \$20{,}000 \\ & \text{Unrounded: } \$220{,}000 \times \frac{0.5}{4.76} = \$23{,}109 \end{aligned}` >}},
or **{{< z `4 cents` `\begin{aligned} & \frac{\$20{,}000}{500{,}000 \text{ lines}} = \$0.04 \\ & \text{Unrounded: } \frac{\$23{,}109}{454{,}740} = \$0.051 \end{aligned}` >}} per line**.
<span data-o4="10,000 times cheaper than seL4"></span>That's **{{< z `10,000 times` `\begin{aligned} & \frac{\$400}{\$0.04} = 10{,}000 \\ & \text{Unrounded: } \frac{\$446.57}{\$0.0508} = 8{,}788 \end{aligned}` >}}** cheaper than seL4.
<span data-o4="Speed doubles every 2 months"></span>And it hasn't stopped: across the models Theorem tested, proving speed doubles every {{< z `2 months` `\begin{aligned} & \text{All eleven models: 2 months} \\ & \text{Only the fastest: } 1.5 \approx 2 \end{aligned}` >}}.

## Cheap things get used everywhere

<span data-o="The Jevons paradox"></span>When something gets that much cheaper,
people don't do the same amount of it and pocket the difference. They do far, far more of it.
Economists call this the [Jevons paradox](https://en.wikipedia.org/wiki/Jevons_paradox),
after William Stanley Jevons, who noticed that better steam engines made Britain burn *more* coal, not less.

<span data-o3="Photos: from $20 to nothing"></span>Take photos. In the 1850s, the most common price for a portrait was
[50 cents](https://americandaguerreotypes.com/ch2.html), or {{< z `$20` `\begin{aligned} & \$0.50 \times \frac{1001.3 \text{ (prices in 2026)}}{25 \text{ (prices in 1853)}} = \$20.03 \\ & \approx \$20 \end{aligned}` >}} in [today's money](https://www.minneapolisfed.org/about-us/monetary-policy/inflation-calculator/consumer-price-index-1800-).
With [the first Kodak](https://en.wikipedia.org/wiki/Kodak), in 1888,
you mailed in the whole camera to get your pictures out, and paid {{< z `$4` `\begin{aligned} & \frac{\$10 \text{ for processing}}{100 \text{ photos}} \times \frac{1001.3}{27} = \$3.71 \\ & \approx \$4 \end{aligned}` >}} for each.
By my parents' time, in 1983, it was [down to](https://guywoodland.co.uk/read-more-about/the-death-of-kodak) {{< z `$1` `\begin{aligned} & \frac{\$6.95 \text{ per roll}}{24 \text{ photos}} = \$0.29 \text{ in 1983} \\ & \$0.29 \times \frac{1001.3}{299.3} = \$0.97 \\ & \approx \$1 \end{aligned}` >}}.
Today, keeping a photo [in the cloud](https://support.apple.com/en-us/108047) for a whole year costs {{< z `$0.0005` `\begin{aligned} & \frac{0.003 \text{ GB}}{200 \text{ GB}} \times \$2.99 \times 12 = \$0.00054 \\ & \approx \$0.0005 \end{aligned}` >}}.
<span data-o4="So now we photograph lunch"></span>When each one cost a dollar, you saved them for birthdays.
Now you take six of your lunch, and humanity takes {{< z `2 trillion` `\begin{aligned} & 2.2 \text{ trillion, estimated for 2026} \\ & \approx 2 \text{ trillion} \end{aligned}` >}} [a year](https://photutorial.com/photos-statistics/).

<span data-o3="Light"></span>Or take light. At the dawn of history, making as much light as one candle gives off in an hour
cost {{< z `0.7 hours` `\begin{aligned} & \text{A candle gives off } 4\pi = 12.57 \text{ lumens} \\ & 12.57 \times \frac{58 \text{ hours of work}}{1{,}000 \text{ lumen-hours}} = 0.73 \\ & \approx 0.7 \end{aligned}` >}} of
[gathering and chopping wood](https://www.nber.org/system/files/chapters/c6064/c6064.pdf).
Today an LED bulb does it for {{< z `$0.00002` `\begin{aligned} & \frac{12.57 \text{ lumens}}{100 \text{ lumens per watt}} = 0.126 \text{ watts} \\ & 0.000126 \text{ kWh} \times \$0.18 = \$0.0000226 \\ & \approx \$0.00002 \end{aligned}` >}} of electricity in the United States.
<span data-o4="A blink buys 10 hours of it"></span>Even at the [federal minimum wage](https://fred.stlouisfed.org/series/STTMINWGFG) of $7.25 an hour,
you earn that in {{< z `0.01 seconds` `\begin{aligned} & \frac{\$0.0000226}{\$7.25 / 3{,}600 \text{ seconds}} = 0.0112 \text{ seconds} \\ & \approx 0.01 \end{aligned}` >}}.
If you got paid to blink, a single blink would buy {{< z `10 hours` `\begin{aligned} & \frac{0.1 \text{ seconds, a quick blink}}{0.01 \text{ seconds}} = 10 \end{aligned}` >}} of candlelight.
<span data-o4="Which is why we light empty lots"></span>So we light up empty parking lots all night, and nobody thinks twice.

<span data-o3="My own dictionary"></span>It even happened to me. My Finnish dictionary, [`tsk`](https://taskusanakirja.com/),
started out as [an open source program in Go](https://github.com/hiAndrewQuinn/tsk), and the full version needed {{< z `3 GB` `\begin{aligned} & 2{,}780{,}512{,}256 \text{ bytes} = 2.78 \text{ GB} \\ & \approx 3 \text{ GB} \end{aligned}` >}}.
Then I rewrote it, closed source this time, in Rust, and now the whole thing fits in {{< z `20 MB` `\begin{aligned} & 15 \text{ MB of memory, all-in} \\ & \approx 20 \text{ MB} \end{aligned}` >}}.
<span data-o4="So now it runs in your browser"></span>I didn't just pocket the difference. It's now so small that I can serve
the entire dictionary as WASM (WebAssembly), a way to run real programs inside a web page,
so [you can use it right in your browser](https://taskusanakirja.com/).
From what I can gather from the analytics, that is by far people's favorite way to use it.

<span data-o="Why would that happen?"></span>Why does this happen? Imagine ice cream suddenly costs a penny.
<span data-o3="You buy more of the same"></span>First, you eat more ice cream.
<span data-o3="You find new uses for it"></span>Then you start doing things nobody would do with *expensive* ice cream, like having a snowball fight with it.
<span data-o3="Other people build on top of it"></span>Then somebody opens an ice cream snowball arena, which needs a truckload every day,
and now there's a whole business which couldn't have existed before.
Each step uses more ice cream than the last, and all of them started with the price.

<span data-o="It's still called a paradox"></span>At least, that's the story. We still call it a paradox because nobody has really settled the debate.
Those reasons all sound plausible, but so does the opposite: there's only so much ice cream you can eat.
<span data-o3="Economists argue about how much"></span>Economists mostly agree that when something gets cheaper to use, people use more of it.
They don't agree on how *much* more, or on how often it's enough to eat up all of the savings.[^rebound]

<span data-o="Supply and demand, with sliders"></span>Let's dust off [everybody's favorite econ-101 model](https://learn.mru.org/courses/principles-of-microeconomics).
Economists draw this with two lines.
<span data-o3="Supply: what gets made"></span>*Supply* is how much of a thing gets made at each price.
<span data-o3="Demand: what people buy"></span>*Demand* is how much of it people will buy at each price.
<span data-o3="They cross at what happens"></span>Where the lines cross is what actually happens. Here, try it:

{{< supply-demand >}}

<span data-o="Lower prices, far more proof"></span>Until recently, the two lines for proven software met
way over on the left: a very high price, and very little software.
<span data-o3="Supply sprinted to the right"></span>Making proofs easier slides the supply line down and to the right,
and it hasn't just nudged over, it has *sprinted* there.
<span data-o3="So expect a lot more of it"></span>So we should expect much lower prices, and much, much more verified software,
*even before* factoring in the Jevons paradox.

<span data-o="Then demand jumps too"></span>Now press the third button. Once proofs are cheap, people think of new things to prove,
so the demand line surges forward as well.[^shift]
<span data-o3="Same price, far more of it"></span>And then something weird can happen: the price ends up right back where it started,
while the amount of verified software just keeps climbing.
<span data-o4="Like my $20 a month for Claude"></span>If that sounds familiar, it's because it's already happening with the models themselves.
They keep getting better, and keep doing more stuff for me, but I still only pay 20 bucks a month for Opus 5.5.

<span data-o="Others see it coming too"></span>I'm not breaking new ground here: Martin Kleppmann
[predicted in December 2025](https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html)
that AI would drag formal verification into the mainstream,
and his argument was mostly economic too.
<span data-o3="Anthropic beat the startups"></span>I even suspected, dimly, that one of the big 3 AI labs would be involved somehow
at a deeper level than merely firehosing tokens.
<span data-o4="I thought demand was too small"></span>But I didn't think demand would be big enough yet for one of them
to get there before all of the startups.
Then, this week, Anthropic did.
<span data-o4="They probably know better"></span>They probably have a much closer read on the actual economics
of the future than I do, so I should revise that assumption.

## Enter Rattle

> Rust on the outside, Lean on the inside.
>
> — [Lil Wayne](https://www.youtube.com/watch?v=0yfArN-e2OU)

<span data-o="Like Rust, only more so"></span>What Anthropic released is [Rattle](https://github.com/anthropics/rattle),
a new programming language "just like Rust, only more so."[^3]

<span data-o3="Rust: fast, and catches mistakes"></span>[Rust](https://rust-lang.org/) is a language for writing very fast programs,
which refuses to build your program if it contains certain common and dangerous kinds of mistakes.
<span data-o3="Rattle: promises you can prove"></span>Where Rattle goes beyond Rust is that it lets you attach
[mathematically provable promises](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md)
to your code, <span data-o4="Proven down to the raw bytes"></span>and then prove that those promises hold
all the way down to the raw bytes your computer actually runs.[^asterisks]
<span data-o3="Lean: proofs first, programs second"></span>In that way it is much more like [Lean](https://lean-lang.org/),
a formal verification language that *can* be used to write general-purpose software,
but it's still mostly pretty painful.

<span data-o="Both of my bets at once"></span>In February I wrote that
[Lean had the best chance of becoming the next lingua franca](/posts/the-long-death-of-programming-languages/),
with Rust continuing to eat everything in sight as my backup bet.
Rattle looks kind of like *both* bets playing out at once,
by creating an unholy chimera of the two.
<span data-o3="Call me, Anthropic"></span>(If anyone at Anthropic who's planning this stuff reads my TILs, drop me a line!)
<span data-o3="Sooner than I expected"></span>My *id* had been eagerly hoping for something like it to drop,
but I'm still surprised we are getting it now, and not 3 months later.

<span data-o="Proven code can be faster code"></span>One of Rattle's demos is a proven-correct version of
[zlib](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/README.md),
a format for squeezing files down that's used practically everywhere.
In a preliminary benchmark it unpacks files *faster* than the fastest unproven library they tried.

<span data-o3="That wasn't supposed to happen"></span>Let's not minimize how important this is!
The usual assumption was that verified software had to be slower,
because it can't cut the same corners.
<span data-o3="But you can prove the shortcuts too"></span>Think about it, though, and that's a silly assumption once proofs are cheap.
Say there are two ways to process some input: a fast one that cuts corners, and a slow one that always works.
<span data-o4="Check first, then pick the fast way"></span>Just check the input first.
If it's well-behaved, send it down the fast path. If it's pathological, send it down the slow one.
<span data-o4="The proof makes cutting corners safe"></span>Then prove that the check never gets it wrong, and that both paths give the right answer.
Nobody used to bother, because every extra shortcut meant another expensive proof.
<span data-o3="Proofs keep getting cheaper"></span>But proving speed now doubles every {{< z `2 months` `\begin{aligned} & \text{All eleven models: 2 months} \\ & \text{Only the fastest: } 1.5 \approx 2 \end{aligned}` >}},
so write all the special cases you like, and prove every one of them!

## It isn't ready, but I bet it will be soon

<span data-o="Not for production yet"></span>Anthropic is
[explicit that you shouldn't use Rattle for anything serious yet](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md),
and that they don't plan to maintain this version.
<span data-o3="This one or its successor will be"></span>My bet is that **something like it will be ready, soon**: if not this one, then its successor.

<span data-o="Take my guess, divide by 10"></span>Why do I think that? Mostly because my gut says
"it will be, in about a year", and that means I still haven't
truly internalized the lesson: just divide all your estimates
by 10 when you know something is being driven that hard
by the underlying models.
<span data-o3="Hofstadter's law, inverted"></span>Think about how crazy this is.
We are living through the real-time inversion of
[Hofstadter's law](https://en.wikipedia.org/wiki/Hofstadter%27s_law).
<span data-o4="It takes less time than you expect"></span>It always takes *less* time than you expect,
even when you take into account the real-time inversion of Hofstadter's law.[^5]

## So, time to rewrite everything?

<span data-o="I run a lot of code"></span>I manage a lot of code in my day-to-day life, both
personally and professionally.
[My GitHub profile](https://github.com/hiAndrewQuinn?tab=repositories&q=&type=&language=&sort=stargazers)
is a *tiny* fraction of that total output; <span data-o3="Most of it runs at home"></span>most of what I run
in practice these days is on my fledgling homelab, really
just a [TrueNAS](https://www.truenas.com/) box and a Mac mini cosplaying as a real server.
<span data-o3="Is it time to rewrite it all?"></span>And ever since the models came out, I've been debating with
myself: Is now the right time to start rewriting everything?
Into what? With what guardrails, what parameters?

<span data-o="The classic answer is never"></span>Joel Spolsky's classic answer is
["never"](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/),
<span data-o3="Old code holds years of fixes"></span>because old code is ugly precisely where it has absorbed years of bug fixes,
<span data-o4="A rewrite throws them away"></span>and a rewrite throws all of that knowledge away.

<span data-o="Promises can carry the knowledge"></span>I think that argument gets weaker once the knowledge can be written down
as a promise that the next version must provably keep.
<span data-o="My own rewrites have gone well"></span>My own experience is a little rosier than Joel's, too.
[It's okay to solve a problem twice](/posts/it-s-okay-to-solve-a-problem-twice/), and I keep doing it:

- <span data-o3="A dictionary: 3 GB became 7 MB"></span>My original Finnish dictionary was inspired by [`finstem`](/posts/the-highest-personal-roi-program-i-have-written-so-far/), a tiny script which I had been using dozens of times a day while learning the language. Rewriting that dictionary from Go to Rust [shrank its biggest database](/posts/replacing-a-3-gb-sqlite-database-with-a-7-mb-fst-finite-state-trandsucer-binary/) from {{< z `3 GB` `\begin{aligned} & 2{,}780{,}512{,}256 \text{ bytes} = 2.78 \text{ GB} \\ & \approx 3 \text{ GB} \end{aligned}` >}} to {{< z `7 MB` `\begin{aligned} & 7{,}460{,}011 \text{ bytes} = 7.46 \text{ MB} \\ & \approx 7 \text{ MB} \end{aligned}` >}}.
- <span data-o3="A news archive: one script, all in RAM"></span>I rewrote the pile of Fish scripts behind [my Finnish news archive](/posts/lessons-learned-from-2-years-of-operating-a-tiny-news-archive/) into one big POSIX shell script. That was a great excuse to play with some of my favorite unfashionable technology: [Perl 5](/posts/llms-make-perl-great-again/), which does the harder parts, [RAM disks](/posts/save-your-disk-write-files-directly-into-ram-with-dev-shm/), because the whole operating system runs from memory and never wears out the SD card, and the humble [cronslave](/posts/consider-the-cronslave/), a little computer whose only job is to run things on a schedule. It took a lot of work, and it's *much* easier to maintain.

<span data-o="Rust now, Rattle later"></span>So here's the plan: rewrite it all in Rust now, and then again in Rattle once it's ready.
<span data-o3="Rattle runs on few computers"></span>Today Rattle only runs on one kind of computer, 64-bit Linux on Intel and AMD chips,
which already rules out an Apple silicon Mac mini. <span data-o3="Rust already runs on mine"></span>Rust runs there happily right now,
and since Rattle borrows so much from it,
Rust seems like the most comfortable waiting room available.

## Further reading from me

- [The long death of programming languages](/posts/the-long-death-of-programming-languages/): the February post where I made those two bets.
- [Binary search isn't about search](/posts/binary-search-isn-t-about-search/): what that tricky little algorithm is really for.
- [It's okay to solve a problem twice](/posts/it-s-okay-to-solve-a-problem-twice/): my case for rewriting things.
- [Replacing a 3 GB SQLite database with a 10 MB FST](/posts/replacing-a-3-gb-sqlite-database-with-a-7-mb-fst-finite-state-trandsucer-binary/): the full story of the Rust rewrite.
- [Claude Mythos and the EU Cyber Resilience Act](/posts/claude-mythos-and-the-eu-cyber-resiilience-act/): what happens when finding bugs gets cheap, too.

[^1]: The exact version: the median wage is $135,980, and wages are about 70% of what an average private-sector employee costs, so a year comes to $194,257. Twenty of them is $3,885,143, and spread over 8,700 lines that's $446.57 each. The seL4 team did their own accounting, too, and got [$362 per line](https://trustworthy.systems/publications/nicta_full_text/7371.pdf) for design, code and proofs together, in the money of the time. They also estimated that doing it a second time, for a new kernel, would cost $127 per line, because 9 of the 20 person-years went into frameworks and tools which already existed by then. That's the part I find encouraging: even before LLMs, a lot of the price of a proof was really the price of being first.

[^2]: The exact version: $220,000 over 454,740 lines is 48.4 cents each, which is 923 times cheaper than $446.57. I counted the non-blank, non-comment lines of C in the library part of OpenSSL 4.1.1, leaving out its tests, its command-line tools and the scripts that generate its assembly code. Theorem's estimate is really based on 5.28 MB of compiled machine code, so treat the per-line number as a rough translation. The nicer way to slice it might be per *user*: nearly 16,000 packages in their survey depend on OpenSSL, so split between them the proof costs $13.75 each.

[^3]: I'm borrowing this one from Dan Carlin, who says in [Hardcore History 62: Supernova in the East I](https://www.dancarlin.com/product/hardcore-history-62-supernova-in-the-east-i/) that the Japanese are ["like anyone else, only more so"](https://podscripts.co/podcasts/dan-carlins-hardcore-history/show-62-supernova-in-the-east-i). He is upfront about borrowing it too: he says a rabbi once said it about the Jews, and that he isn't sure he has the wording right. The rabbi is most likely [Lionel Blue](https://en.wikipedia.org/wiki/Lionel_Blue), the British broadcaster who usually gets the credit for ["Jews are just like everyone else, only more so"](https://www.goodreads.com/quotes/925021-jews-are-just-like-everyone-else-only-more-so). But another version [attributed to Blue](https://quotlr.com/author/lionel-blue) has him hearing it from "an aged rabbi, crazed with liberalism", so it may well be [rabbis quoting rabbis](https://www.youtube.com/watch?v=pr42azVZi3o&list=RDpr42azVZi3o) all the way down.

[^asterisks]: "All the way down" has a few asterisks, and the README is refreshingly upfront about them. The very first step, from the code you typed to the compiler's own internal version of it, is trusted rather than proven. And at the other end, the proofs are about a *model* of the processor and of Linux, which is tested against the real ones rather than proven to match.[^4]

[^4]: There is good precedent for caring about exactly where the proof starts: when [Csmith](https://users.cs.utah.edu/~regehr/papers/pldi11-preprint.pdf) spent about six CPU-years throwing random programs at compilers, the verified middle of the [CompCert](https://compcert.org/) C compiler never coughed up a wrong-code bug, unlike every other compiler tested. The bugs it did find in CompCert were in the unverified parts. Proof doesn't abolish bugs so much as herd them into the corners you didn't prove.

[^5]: [METR's work on task horizons](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/) is the respectable version of this idea: they found the length of task a model can finish had been doubling roughly every 7 months, and guts are notoriously bad at exponentials. Both laws can be true at once, of course, if the original applies to the humans and the inversion to the machines.

[^tested]: Is it, though? A study of 6.3 million Java projects on GitHub found that [only 52% had even one test](https://sulir.github.io/papers/Madeja21empirical.pdf), and many of those were just the example test that comes with a new project. Popular projects do better, at [around 90%](https://arxiv.org/html/2611.38347v1), while the same study found tests in 52.8% of projects which call themselves vibe-coded. So the robots are already about as diligent as the rest of us.

[^testing-research]: A few favorites. Fuzzing: Google's free fuzzing service had found [23,907 bugs in 316 projects](https://arxiv.org/pdf/2103.11518) after about four years. Mutation testing: Google found that developers who use it [write more tests, and better ones](https://homes.cs.washington.edu/~rjust/publ/mutation_testing_practices_icse_2021.pdf). Property-based testing: in a study of 40 Python projects, the average property-based test caught [about 50 times as many planted bugs](https://cseweb.ucsd.edu/~mcoblenz/assets/pdf/OOPSLA_2025_PBT.pdf) as the average unit test, though [a reanalysis of the same data](https://github.com/Harsh23Kashyap/pbt-within-mutation-reanalysis) disputes that the gap is anywhere near that big.

[^ceiling]: This is a ceiling, not a forecast. Jane Street's average includes its traders, and Meta's offer is a press report about one person, so you couldn't really hire a whole team at that price without moving the market. The gap does happen in real life, though: by the time the seL4 paper was published, its own author list noted that one of the team had already left for VMware.

[^crash]: In 2014, a bug called [Heartbleed](https://heartbleed.com/) let anybody on the Internet read the private memory of a server running OpenSSL, passwords and all. The faulty feature was switched on at [17.5% of secure websites](https://www.netcraft.com/blog/half-a-million-widely-trusted-websites-vulnerable-to-heartbleed-bug). And it's not ancient history: OpenSSL's [own list](https://openssl-library.org/news/vulnerabilities/) has 69 vulnerabilities numbered for 2026 so far, and [all 12 in January's release](https://aisle.com/blog/aisle-discovered-12-out-of-12-openssl-vulnerabilities) were found by one company's AI. The state of the art is to prove small, critical pieces: Firefox uses proven encryption code from [HACL*](https://hacl-star.github.io/), and Google's fork of OpenSSL uses some from [Fiat Cryptography](https://github.com/mit-plv/fiat-crypto). Nobody has proven all of OpenSSL yet.

[^model-hour]: That's the big assumption here. Theorem priced its estimate at $40 per KB and 0.5 KB per hour, which is $20 per hour. If the December model costs more per hour than that, the saving shrinks to match. Their benchmark also uses small programs, of 0.5 to 2.5 KB each.

[^rebound]: They call it the *rebound effect*, and it's only a full-blown Jevons paradox if people end up using more of the thing in total than before. [Kenneth Gillingham's overview](https://resources.environment.yale.edu/gillingham/Gillingham_14_ReboundEffects.pdf) finds strong evidence that rebounds exist, but estimates of their size "range widely depending on context and location". Steve Sorrell [reviewed the evidence for the full paradox](https://www.sciencedirect.com/science/article/abs/pii/S0301421508007428) and found it suggestive, but far from proven.

[^shift]: Strictly speaking, you can get a Jevons paradox without the demand line moving at all. If people are sensitive enough to the price, sliding down the same line is enough, and that's what the second button shows. The third button adds the new uses, the ice cream snowball arenas, which nobody would have put on the original line. I picked the size of that jump so the price lands back where it began, to show that it *can* happen, not that it will.
