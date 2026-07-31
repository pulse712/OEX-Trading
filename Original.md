this is project post 'I need an expert who can dive straight into my finite-state-machine rules and tighten every transition that fires automated orders. The signals originate in TradingView, flow through our existing TS-EL strategy layer, and finally route to our TS execution servers; what’s missing is rock-solid OEX logic sequencing that calls entries and exits at precisely the right state change.

Your mission is to examine the current state diagrams, rewrite or refine the conditions that trigger both entry and exit signals, and leave me with a deterministic, test-backed model that my coders can wire up without second-guessing. You should already know how to structure order-execution logic for program trading, be comfortable thinking in discrete states rather than linear indicators, and have a proven feel for high-frequency timing issues typical of OEX instruments.

Because we already have in-house coders and an operator, I’m not asking for implementation—they will translate your logic into Pine Script/EL code. I’m asking for the optimized rule set, supporting rationale, and verification evidence so we can drop it straight into production. I’ll supply the current diagrams, trade logs, and performance metrics under NDA the moment we agree.

Deliverables (must-haves)
• A fully documented FSM map with precise guard conditions for every state transition covering both entry and exit paths
• Edge-case and timing test scenarios that prove each transition behaves correctly on OEX historical data
• A short hand-off brief that pinpoints any remaining assumptions or configurable thresholds

Urgency is real: I’d like to begin reviews within 48 hours and lock the final logic no later than next week. If you thrive on sharpening trading algorithms under tight deadlines, let’s talk.'


and this is interview data '1. autovector01@gmail.com
Professional Background (2-3 minutes)
Hi Ed, thank you for taking the time to meet.
I'm a full-stack software engineer specializing in backend architecture, trading systems, automation, and real-time applications. My work focuses on designing deterministic business logic 
I've worked extensively with finite workflows, event-driven systems, API integrations, payment systems, and real-time communication where every state transition has to be predictable and testable.
What interested me about your project is that you're not looking for another Pine Script developer—you already have developers. You're looking for someone who can analyze the trading logic itself and produce an optimized deterministic rule set. That's exactly the type of architectural work I enjoy.

2. Reference Projects
1. Lootpad – Blockchain Trading Platform
https://lootpad.tech
On Lootpad, I was responsible for designing and developing the backend architecture that powers the platform's trading and blockchain transaction workflows. I implemented wallet integration, managed smart contract interactions, and built the event-processing pipeline to ensure transactions were executed in the correct sequence. Since blockchain transactions are asynchronous and involve real funds, I designed the system with strict state validation, duplicate execution prevention, and failure recovery mechanisms. This experience taught me how critical deterministic state management is when building systems where timing and execution accuracy directly affect financial outcomes.

2. Crypto Gateway Server
In another project, I developed a crypto gateway server that handled secure digital asset transfers between different systems. My responsibility was to design the execution workflow so that every transaction progressed through clearly defined states, from request validation and authorization to execution and confirmation. I also implemented reconciliation and recovery logic to ensure that interrupted or failed transactions could be safely resumed without creating duplicate transfers. The project required careful attention to sequencing, validation, and reliability because every transaction involved real financial assets.

3. Marketplace Platform with Escrow Payments
I also built a service marketplace platform that included a complete booking and escrow payment workflow. Although it wasn't formally called a finite-state machine, the underlying architecture followed the same principles. Every booking moved through predefined states such as request creation, provider acceptance, payment authorization, service completion, and fund release. Each transition depended on explicit validation rules, ensuring that users could only move to the next stage when all required conditions had been satisfied. Designing these workflows reinforced the importance of deterministic business logic and preventing invalid or duplicate state transitions.

4. AI Workflow & Automation Platform
I have also worked on AI-driven automation platforms where my role focused on designing backend workflows and decision pipelines. These systems processed information through multiple stages, including validation, routing, execution, and error handling. Rather than relying on isolated functions, I designed structured workflows that ensured every decision followed a predictable path and produced consistent outcomes. This experience strengthened my ability to analyze complex process flows, identify logical gaps, and create reliable rule-based systems.

Relating Your Experience to Their Project
If they ask how your experience applies to their trading system, you can say:
Although the industries are different, the engineering principles are the same. Whether it's a blockchain transaction, an escrow payment workflow, or a trading signal, the system must move through well-defined states with clear guard conditions. My experience has been building deterministic workflows where every transition is validated, duplicate execution is prevented, and the process behaves consistently under both normal and edge-case scenarios. That's the same mindset I would bring to refining your FSM logic for automated trading.


3. Relate Your Experience to His Project
Say something like:
What stands out to me is that your issue isn't whether TradingView can generate signals. It's ensuring that each signal only triggers under one valid state transition, without ambiguity or race conditions.
My focus would be on making every transition deterministic so that identical market conditions always produce identical execution behavior.

4. Possible Questions They'll Ask
Q1.Have you built options trading algorithms?
Best answer
I've worked extensively on trading platforms and execution workflows. While every strategy is unique, the engineering principles are the same—deterministic state transitions, validation logic, event sequencing, and execution safety. My role here is to optimize that decision logic rather than invent a trading strategy.

Q2.What is wrong with our current FSM?
Answer
Based on the documentation, I believe the biggest issue is that stochastic outputs are directly influencing guard conditions. That introduces ambiguity. I'd move toward explicit binary guard conditions so every transition has a single deterministic outcome.

Q3.How would you approach the review?
Answer
Understand every state
Map every transition
Review every guard condition
Compare against historical trades
Identify invalid transitions
Test edge cases
Produce revised FSM

Q4.How do you validate your logic?
Answer
I don't rely on theory alone. I compare each proposed transition against historical trade logs, replay scenarios, and edge cases to verify that the FSM behaves consistently before recommending it for production.

Q5.How do you prevent duplicate entries?
Answer
By making transitions state-dependent rather than signal-dependent. Once a transition occurs, the FSM should not allow re-entry until all guard conditions for the next valid state are satisfied.

Q6.Would you rewrite our strategy?
Answer
No. My goal isn't to change your trading strategy. It's to make sure the existing strategy executes consistently through deterministic state transitions.

Q7.Can you work with our developers?
Answer
Absolutely. I'll document the guard conditions, assumptions, transition logic, and test cases clearly so implementation is straightforward for your engineering team.

5. Questions You Should Ask
About the Current System
How many FSM states are currently active in production?

Have any transition paths already been identified as unreliable, or should I assume every transition is open for review?

How are guard conditions currently defined—purely rule-based, or do they include probabilistic or indicator-derived inputs?

Do you already have historical examples of both successful and failed transitions that should serve as reference cases?

Are there latency constraints between TradingView, the TS-EL strategy layer, and the execution servers that I should account for during the review?

About Deliverables
Would you prefer the revised FSM documentation in diagram form, written specifications, or both?

Are there any configurable thresholds you want preserved, or am I free to recommend adjustments where the data supports it?

How will the final logic be validated before deployment—simulation, paper trading, or limited live testing?

Timeline
Once I receive the complete documentation and trade logs, what milestone would you like to use for reviewing the first draft of the optimized rule set?

If They Ask "Why Should We Hire You?"
Because you're not looking for someone to write Pine Script—you already have developers. You're looking for someone who can analyze the logic objectively, eliminate ambiguity, and deliver a deterministic FSM that your team can implement with confidence. My experience designing event-driven systems and state-based workflows aligns well with that role.





Meeting script (1st part)

The— Put in the, um, in the description at freelancer and as people have bidded, and you were in the top 5, and so we're trying to figure out who can do this quickly because they know what they're doing. And so that's kind of hard to figure out when you've got the constraints of what we got here. So I'll do my best, uh, so I'm going to share screen.

And are you able to see that screen?

Okay, and you should see an email here. FLTQROEXFEEECSC solution. I've got my arrow up there. Can you see that okay? Okay. So that's for Freelancer TQR is my technology. It's called Theory of Quantitative Relativity, OEX is the order of execution. There's 3 components to the algorithm. Market situation, market strategy, and order execution component.

FEE is false entry and exits. CS is the cycle state solution. And, um, I'll start here. Let me know if this all comes up okay. So can you see 8VA? Performance summary? All right, so, so this is where we're at as of, uh, I don't know what the date this is, 6/11. Yeah, so— but we're running this consistently.

It's the algorithm is on a platform, uh, that's using TradingView. And that's been designed by a programmer. And so the algorithm's running 2 to 300 securities simultaneously. And this is a general representation. Nothing's changed because we haven't got the solution coded in. And, uh, the problem is is that I'm not a logic person.

I've got a law degree from University of Miami. And Ed is in electronics in power supply systems. So we need a logic expert. And—

So here we are. But, uh, the theory of the technology is, what I've done is, the TQR, or quantitative relativity, posits the physics of electronic exchange markets. So it operates based on what I posit to be the physics itself. And so you start off with the mathematical spaces, topology, and it operates at any timeframe and in any electronic exchange market.

So all 6 financial markets. It's been tested and the key is you can see is this outcome that's taken the time, the years to develop. 94% of daily P&L is unrelated to which way the market went. So it's noncorrelated to the markets. You understand what that means? Right. So if the theory is we've proven the theory to be correct, we've traded it real money, we've made money, we're automating it.

So we can scale. And the issue is, in the logic sequencing, and specifically you see here, it's efficiency. And efficiency if everything's correct, you got something, I don't know what it is, the efficiency is important. And that's because we have a nonlinear component built on the linear component.

And if you know who, you know who Paul Wilmette is in London?

Hello? Do you know who Paul Wilmette is in London? Paul Wilmette?

I couldn't understand. Yeah, Paul Wilmette.

Okay. So he talks. About how 99% of the algorithms out there are linear versus nonlinear. And so this has a nonlinear component, which means that the system operates between 80 to 100 percent efficient. And the profit factor, therefore, corresponds. And the problem we have if you take down and if you look— I mean, slide this up so you see this gross profit number here.

And you see the losing— so what the system is consistently doing. Here, it made 328,000, but it only nets 136. And that's not TQR compliant. And the breakdown, the breakdown is in the logic. It's generating false entries and exits exactly

for what you put into your. Give me a second here and I'll pull up the—

pull up your bid.

There we go.

Ed Quants. Sean. Yeah, so did you write this or is this all AIassisted? Or when you wrote the bid, who wrote it? Who, AI, or together? Or— got it. So—

You say in the bid—

You say in the bid— let's see. I'll approach first test strategy testing the current state diagrams against the trade logs. To identify latent bottlenecks in transition overlaps. For refining— yeah, for refining the guard conditions and isolating each state. That is the core issue here. Have you used trade station before?

Okay, great. So from pending entry to risk neutral, I eliminate the ambiguity that leads to slippage or missed calls. Yes, slippage isn't the issue. And mistakes isn't the issue. The issue is filtering out the false entries and exits. Which have.

Consistently ran— Under the version of the algorithm that you see here, 8VA.

And it's showing up. Because it's not so much where you talk about comprehensive FSM map where every edge case is accounted for, supported by a battery of discrete state verification tests. Yeah, state verification or ambiguity in the conditions and events in the block logic defining each state. And defines exact triggers for every state change.

And that's exactly it. So that part of your— that part of your bid is what caught our attention. It wasn't the most succinctly put as others, but it got you into consideration here. So yeah, that 136,000 dollar net number you see up here, should be— yeah, should be somewhere around 260,000 dollars.

It should only give up no more than 20 percent

and I'll— the easiest. Way for me to explain it, if you come down here and you see how well— I don't know, can you see this distribution table okay? Right. So you see this down here. Worst 5,000. This— yeah, this— none of this in through here. Except for the— except for the hugging of the 0 percent line.

Because the drawdown on the system operates the nominal condition is no more than 2 percent. And then depending on volatility, it could be up to 5 percent. But it's. It's all within acceptable parameters from an industry standard. But it isn't representative of the efficiency of the algorithm that we've been able to do real time, real money, and with manual and semiautomated execution.

With a kill switch. And so we want it fixed before we launched. That's the bottom line. We want it fixed. And we haven't found anybody to do it so far. I've gone since last September, I have gone through a supposed AI guru in Philadelphia, then a PhD in math down in Palm Beach, and then a— I don't know what you want to call them, but he was— I'm a veteran and I attended a DAV, Disabled American Veterans, program for startup, veteran startup founders.

And I was introduced to him there. And he was with Techstars actually. And he wanted to crack at it. And he did a good job up to the point as with everybody else, that the logic. And then kind of wasn't able to close the deal.

So that's the— Which I guess you would call the metric description of the problem. Do you understand? Any questions?

You got it.

So let me get out of this and let me go back. Because I've got a— oh, shoot. Let's see. Set the email right there. There we go. Okay. So that was a summary. Now, I don't think you've seen anything including the pitch deck, correct? You haven't seen the prelaunch deck.

Hello?

Yeah.

You haven't seen the prelaunch deck, I presume. Oh, you saw this?

Can you hear us?

Oh. Okay. You want me to try calling you back? You know what, maybe like with cell phones where we got to start the call all over again every 5 or 10 minutes. I don't know. It's your call. I don't know. It could be a data thing.

Okay. You want to call us back? You want to call us back?

Yeah. Okay. That may help. Okay. So we're going to— we're going to hang up.

I don't know how to hang up.

Summary (1st part)
Meeting Minutes
1. Meeting Topic
Initial screening and background discussion regarding a potential collaboration, involving the presentation of project files and intellectual property (IP) agreements.
2. Participants
Internal Team: Douglas, Ed, and an unnamed partner.
External Candidate: Sean.
Third Party: Dorothy S. (Profile accessed via recruiter platform).
3. Meeting Content Summary
Technical Setup and Connectivity Issues
The call began with audio checks and volume adjustments.
The internal team attempted to share their screen to show project files to Sean.
Significant technical difficulties arose, including lag, audio dropouts, and inability to establish a stable video connection for Sean.
The team attempted to add a third party (Dorothy S.) to the conversation via a link provided by the recruiter platform but encountered issues locating the correct interface elements to invite her.
Attempts to enable cameras on both ends failed due to permission settings or platform limitations; Sean remained visible only as a static image rather than live video.
Discussion of Project Materials and IP Agreement
Douglas explained that before sending confidential physical files, an Intellectual Property (IP) agreement must be signed.
To provide context, the team intended to display digital files and diagrams on the screen during the call.
The team reviewed Dorothy S.'s profile on the freelancer platform to assess her background and fit for the role.
The discussion focused on verifying if Sean’s background aligns with the project requirements.
Resolution of Connection Problems
Due to persistent connectivity issues where Sean could not see the shared screen or appear in live video, the team suggested reversing the connection method.
It was proposed that Sean initiate the next call using the contact information available on the freelancer platform to potentially resolve the audio/video handshake issues.
The current session was terminated with the understanding that Sean would call back.
4. Conclusions
Status: The initial meeting was inconclusive due to technical failures. No decisions were made regarding hiring or project assignment.
Next Steps: Sean is expected to initiate a follow-up call to test connectivity and proceed with the background discussion and file sharing.
Prerequisites: An IP agreement remains a mandatory step before any confidential documents are shared physically.
5. Meeting Content Evaluation
Technical Failure: The primary obstacle was the inability to utilize core features such as screen sharing and live video conferencing effectively. This hindered the presentation of necessary visual materials and prevented a full assessment of the candidate's communication capabilities.
Process Adherence: The team correctly prioritized IP protection by withholding physical files until an agreement is signed. However, the reliance on a complex multi-party setup within the freelancer platform complicated the workflow.
Efficiency: The session was largely consumed by troubleshooting technical issues rather than substantive discussion, resulting in low productivity for this specific time block.


Meeting script (3 part)

Hello.

Can you hear us? Uh, is that— is that any better?

Okay. Yeah, we can— we can hear you a lot clearer now.

So, you know, the only thing I find is a delay. I don't know if that's because we're going through freelancer. Is that how this works?

Hmm. Okay. Is this call recorded?

Is this call recorded?

Hello? It— oh, is this a recorded call? Yeah. Are they— they're recording the video and the audio?

Okay. All right. So I can't really give proprietary information off a recorded system.

How— how can we talk to you direct? So we can get a better connection. The only thing you can.

Well, if we— Okay. Well, you know what, let me continue. And I'll show you what I can. Fair enough? Okay. So, um— Oh, could I— could I ask a question here? Sean? Uh, I'm very— on your bio. I looked at your website. All the information. And it showed that you were a, uh, a blockchain person. Is that correct?

Yeah. And have you done that for quite a while, or—

I couldn't understand him. You're covering AI what?

Ah. And have you traded? What have you traded?

And you've done specifically finite state machine sys— uh, uh, algorithms? State machinebased algorithms?

Oh, okay. Um, let's see if I can get back. How do we— oh, let's see. Where's the email? Uh, I— I'll go over here. Uh— There. Oh, right. Okay. So you can see the picture? Well, let's see. We're not sharing, are we? Are we sharing? Yeah. We are sharing. Okay. So let's see. We're sharing. Oh, okay. So where we got to go?

Uh, let's see.

Uh, I'll go back to the first one there. Okay. Go to Google. Hold on. We're trying to get to, uh— Yeah. Oh, go back to Google. Click there. There we go. Okay. There we go. Yeah. Okay.

You should see— You should see the email now. Can you see the deck? Okay. Good. So, um, this picture— uh, I can make it bigger. Hold on. Let me know when you can see the actual chart. Can you see the chart okay?

Right. It's just a picture of price action, right? Nondirectional. Goes down, goes up. You have a session break. Starts down, goes up, goes down. Right. So I don't know how familiar you are with financial markets. You've heard of random walk theory? Okay. So— um— random walk theory has been the prevailing theory since postWorld War II.

And, uh, I did a threeyear— uh, uh, tutelage under Victor Niederhoffer. You ever heard of Victor Niederhoffer?

Right. He— he was Soros used him for a trader. And, uh, um, he's done some books, and he taught, uh, graduated Harvard, but I believe he— he taught at Stanford. Uh, and in the '70s. Um, and my understanding is you— you attended Stanford?

Where— where's your— where's your formal education?

Stanford. You know, Stanford University, California.

Okay. Um, what— what was your— what was your field of study there at Stanford?

I didn't hear him. What did he say? What did you say? Computer. Oh, computer science. Okay. So you are familiar with state machine design. Got it. Um, okay. So— so the theory of random walk

when I started working on the project, I was pitched a deal as a trustee to a trader firm, trading firm, uh, had the theory that Einstein's theory of relativity applied to financial markets, specifically electronic exchange markets, because of the XY axis, right? So— um— yeah. That led to, uh, uh, past 20 years of research and development.

And that gives us— can you see that picture okay? Can you see the chart picture? Right. So this is what we call a pretty picture. You have an entry. Uh, you have your first exit, your second exit, your third exit. And it's a very simple version. One is a very simple logic sequence, state machine. Uh, structure.

You've got, uh, the machine is off. You turn the machine on. You enter into a, uh, first type of stateless area. Until— until— uh, all the, uh, outputs, which are binary, uh, zeros and ones, that's in the market strategy component. The binary is used to generate the nonlinear. Uh, component based on the linear component.

And once that's all calibrated, we'll say you can see my cursor okay on the chart? Yeah. We'll say that everything was calibrated by here. And so— uh, the system— uh, said that the next, uh, entry point was here. So at this point, this machine goes from having been off, uh, to on. And the market's open.

And it's in this stateless period. And once it's calibrated, it stays in that stateless period until you actually have an actionable, an authorized entry. Uh, an AE, authorized entry. And so here was your authorized entry. Uh, once you have an authorized entry, and it goes in three shares. You'll see the three down here.

And this is trade station, by the way. Um, it then looks— it then looks for distinguishing between consolidation versus retracement or reversal. If it's retracement, it has two— and there's two types of exits. There's the first type that's called a retracement exit, and there's two types. You can go from three to two, and you go— can go from two to one.

So here you see it went from three to two. And here you see it went two to one. Those are your exit— uh, retracement— uh, type of, uh, category. Uh, the other— those two retracement exits, there's three more, and they're called the reversal. Reversal exits. And— and here is a reversal exit. It went from one to zero.

But it could go from three to zero, or from two to zero, or one to zero as it did here. And, uh, the idea of the theory is, is that, uh, where Einstein discusses under general relativity, he discusses the idea of a system of coordinates relative to time frames. And that's the basic— uh, design of the algorithm.

Which is the theory. I've got a 215page book that posits the theory of quantitative relativity.

So— so the problem isn't generating these types of positionmanaged, uh, uh, account entries and exits. The problem is consistency. Which gets us back to the performance summary you saw. Um, you— you— you with me? You follow? Okay, great. Great. So where that lies— the solution, if you can see— see the binary here.

Let me move the— there you go. So you can see the binary, right? Right. And— and this is a simplification of the tiers. You got tier one, tier two, tier three, four, and five. And you've got a sorted row. Within each of those tiers, measuring both the linear and nonlinear correlation of price action with each, uh, time frame interval, as the— as the market progresses.

The key is, is that the system does not look to the left of the last— it does— the system only looks to the left of the last time interval. It does not look to the right. You understand what that means? Yeah. The way we're able to achieve optimal efficiency and the theory says optimal efficiency is 94.45%.

Uh, and that really means one losing trade out of 10, and that losing trade should be within what we call the acceleration spread, which if you just look at a given bar, price bar, you have a high and a low, right? Yeah, you have a high and a low and a close. So— so whatever that spread is, uh, that's where that loser should be.

You're also going to have one to two— what you would call flat— flat trades. Uh, and just by virtue as I discussed in my book, it's really a flip of a quarter. You might have two flat losing trades. You might have two win— winning losing trades. One each is the kind of the— the normal distribution.

Uh, and they're flat because they occur

within the spread— spread of that acceleration.

Uh, aspect, uh, of the order execution efficiency. Um, and that's why when you saw the distribution of the red dots for the losses, you— you see them cluster around the zero line. You shouldn't see anything past, uh, that— the clustering around the zero line. Once you start leaving the zero line, you have a systemic issue.

And that took, uh, that took some time to figure out. And I have— and I've got the solution and I've got the market situation and market strategy components organized but I can't complete them in the order execution component because I can't construct the order execution logic. It's just beyond me.

And it's turned out to be beyond— um, I don't know. I've got 75 grand since September into three attempts to do it. As I said, the guy who was supposedly the AI genius in Philadelphia, the PhD in math down in Florida, and then the tech stars, knowitall in, uh, in— in Virginia. And so then Ed came in and said, "Hey, let me see if I can find somebody."

And he has. He has. So he's found a bunch of people. So here we are. And. That's— that— have you got a clear picture now in terms of what I'm talking about in the general issue?

Sounds like a great email.

Yeah, it sounds like you're reading something.

It sounds like you're reading— reading an answer.

Do you know what I mean? The cadence. I— um, it's just something you learn in law school. I mean, the cadence. It sounds like you're reading an answer, which I don't know how you're doing it, but anyways. Um, I can't tell. I frankly, I don't understand you. I have a hard time understanding. Um, you.

And I think to go forward, I'm going to have to come up with a better communication system because if I can't understand you, I can't. Help you understand what the problem is. And— and I can't understand actually what your answer was, what you just read to me or said to me.

Does that make sense?

How do I get back? How do I get back to the email here? Hold on. I'm going to— I'm going to— so you— Oh, hold on. Here we go. Okay. So can you see my screen? Okay. So— so from there, we go to the truth table and I have a— I have the truth table with the logic and there's the states, uh, that— it's a simplified, uh, because, uh, it's all proprietary.

But, uh, yeah. I have a— just so you know, the truth table and the rule sets are set up. Um, and then if I can get— there we go. Uh, and then the logic model, uh, has been developed and is— the logic model is— is optimal. I— it has two states. It has the— that's what I was going to try to explain— Let's see if I can get back here.

That's what I was going to try to explain if— can you still use— you understand me okay? Okay. So the— the— the logic model this is, I don't know, this was Monday or something. But you can see the— the— the trade station report and again, you can see at the time I think it was Monday, we had made 3,000— 3 grand.

But the gross was 54 and it was what? 66% efficiency but the problem is that 2,000 number. We shouldn't be— we should— on 55— 5,400, you know, we should have given back 400, maybe 40— maybe 1,000 bucks. 10, 20%. And— and you can see if you can see this, you can see that this was a false entry right here.

Shouldn't have gone in here. It wasn't— you had no calibration. You didn't have calibration. So you were— this is all statelessness. So that stateless hasn't been correctly organized in the order of execution component. Oh, nice. There we go. So you can see that this entry appears to be aligned with the algorithm and so it's a correct entry.

But it exited here and if you can see from here from the correlation, you see all blue, it shouldn't have exited. That's a false exit. And that false exit created a false entry. You. Me? Okay. And—

Yeah. Let me just finish the presentation here first so we're clear on where— where— where— we're clear. And— and I can share— I'm sharing too much already, Sean, quite frankly. Um, I— I can't do this on recorded. So— but I'm showing it to you because that way you understand the problem, right? And so— and this is the same thing.

This is a false exit. These exits are being generated because of this— this re is called— this is my solution, by the way. This was generated as my solution. So— so it— it— we're— where it should have gotten out was right here. And it did go out right here. And it shouldn't have reached here because of the midcycle logic issue.

And, uh, let's see. Where's that? And here's somewhat of an analysis. Yep. Hold on.

There you go. So this is an analysis of the compliance where we break it down and we go and you see FB, false entry, FE, false entry, false entry, OMC, STLS, that's the OMC stateless. This is all stateless here. Again, it deals with calibration. And making sure the system's ready to, uh, determine an actual authorized entry.

Uh, which— which you— which you get which you get right in here. Uh, and— and would have gone in somewhere right in here. That's a false exit. Uh, you wouldn't go in here because you would have already been in back here. And so you can see it's the perfection of the logic sequencing that— that is the issue.

So in the— Come on. In the— the code is 5,200 lines and where the issue is here, you can see this is the order execution logic. It's right now it's 200 lines. It probably should be— And I'm not an expert coder or a logic guy, but it should probably be— you know,

maybe— 400 or 600 lines of— of actual logic sequencing. And that's because the guy who did this has a PhD in math but not in logic. And, uh, so— uh, I include this here because this is the actual system that generated your— uh, the— the performance summary, the APA performance summary that you see.

And, uh, uh, these are the tra— these are live trades. Or trades completed but, uh, under the trading system, which is built from— from, um, TradingView. Have you worked with TradingView? Okay. So that's— that's kind of the back end of this— this— this project is this is this problem then gets— uh, you become a member of.

18 and, uh, I want to, uh, construct, uh, that— that our own TradingView where you've got— uh, the trading component in your— in built with the compliance component that you see here. And you can see all the functions up here. You can click and turn these things on and off. Uh, so— and this is the theory of quantitative.

You see the C in right here, which is the entry point. You know you don't have an entry here because of all this resistance up here. That is from the nonlinear linear correlations that the algorithm does. So this potential entry— this potential entry— are filtered out because they're false entries.

And you're authorized entry is here. And then you see here is your first potential exit. Um, and then it continues up to here. So the— We're looking for someone who's really an expert who doesn't need a lot of, uh, prime— priming or education. And— Doesn't need babysitting. Well, we can give you the code and you can come back to us in a, you know, if it's— if it— the— the— the guy in Philadelphia had from August to January, um, the second guy, the PhD, took from December to January.

And help me get the math file. I mean, I've actually— where E equals MC squared, it's QR equals ET minus RT. So I've actually got the proof of the math formula to go along with— Well, it complements the provisional patent filed in March of 2021. Um, but it's the— that— that— just what you said in your bid.

So— um, yeah. I don't know, but I'll— uh, that's— that's where we're at. And if you can figure out a way where we can have a— have a— have a functional conversation and we can. Know your— know your a little bit. Um, then, uh, we'd be interested in pursuing this with you. And, uh, Ed will send you the IP agreement.

And then you guys figure out how you're going to have a conversation about. We want— we want— this is, uh, I'll leave it to Ed to tell you that once we get the IP signed and we can figure out how to do this. Yeah. Yeah. We're working on that. Is that fair enough?

Uh, well, I— yeah. Actually, Sean, I have the solution. I don't— I don't need anybody coming up with any more solutions. Like the last three guys. What I want— what I want is someone who can do what Ed put in the bid and what you say you can do in the— in— well, what he put in the offer and what you said in the bid.

I want someone who can eliminate the ambiguity in the state changes. And put it in the added guards that I've provided with the updated code that is only half implemented in the, uh, in that 5,000line strategy that you saw running. So— so, if you can do that, uh, right, then Ed will— yeah. We'll— we'll— we'll— you'll have a spot.

Hey, Sean. Uh, does this all really make good sense to you?

Okay.

Uh, go ahead.

Oh. Okay. Okay. Okay. So— so you think you could do this? I— I guess that's my question. Okay. Yeah. We're— we're right at the tail end, like Doug said. We've got this— uh, last logic issue to solve. And once that's solved, then we're going to go trade. We could trade now, but we don't want to trade as you saw the.

Anomalies that were coming up. Because who knows when those would even reverse in the future in some way. So if we get the logic correct,

does that make sense? Okay. Uh, yes. I'm going to— I'm going to send you the IP agreement. If you would sign that, just send it back. And then— uh, you and I'll try to figure out a. Okay. Where we don't have any phone lag. And, uh, garbled talk because of data scrambling or whatever it is. So we can really look at this.

Because Doug and I have agreed based on what you had put in the bid that if you could achieve that



Summary (3 parrt)

Meeting Minutes
1. Meeting Overview
Topic: Technical consultation regarding the completion of a proprietary algorithmic trading system.
Key Participants: Doug (Client/Project Owner), Sean (Potential Developer/Consultant), Ed (Facilitator).
Context: The client is seeking a developer to resolve specific logic issues in an existing order execution component of a quantitative trading strategy based on "Quantitative Relativity."
2. Project Background and Theory
Core Theory: The system is built on a theory of "Quantitative Relativity," positing that Einstein’s theory of relativity applies to financial markets, specifically electronic exchanges. This involved 20 years of R&D.
Algorithm Structure:
Utilizes a state machine design with binary outputs (zeros and ones) to generate nonlinear components from linear data.
Employs tiers (Tier 1–5) measuring linear and nonlinear correlations of price action across time frames.
The system only looks to the left of the last time interval (no looking forward/right), aiming for optimal efficiency.
Target Performance: The theoretical optimal efficiency is stated as 94.45% (one losing trade out of ten). Losses should cluster around the zero line within the "acceleration spread."
Education/Authority: Doug cites three years of tutelage under Victor Niederhoffer (former Soros trader) and holds a Computer Science degree from Stanford University. He references a 215-page book detailing the theory.
3. Current Technical Challenges
Primary Issue: The project has stalled due to failures in constructing the Order Execution Logic.
Previous attempts by three other developers (including a PhD in Math) failed to complete this component.
Existing code is approximately 5,200 lines total, but the order execution logic itself is only ~200 lines and is considered insufficient/incorrect. It should likely be 400–600 lines of proper logic sequencing.
Specific Bugs Identified:
False Entries: Trades entering positions without proper calibration (statelessness issues).
False Exits: Premature exits caused by mid-cycle logic errors, which subsequently trigger false entries.
Logic Sequencing: The core problem is the ambiguity in state changes. The client needs someone to eliminate this ambiguity using provided "added guards" in the updated code.
Platform: The backend is built on TradingView. The client intends to construct a custom TradingView environment integrating compliance and trading components.
4. Discussion of Candidate Capabilities
Communication Barriers: Significant difficulties were noted regarding audio clarity and understanding each other. Doug expressed frustration with the delay and garbled speech, suggesting it hinders effective technical discussion.
Sean’s Assessment:
Sean acknowledged the complexity but confirmed he understood the general issue.
He agreed that the task involves resolving the final logic issue regarding state change ambiguity.
Sean indicated that once the logic is corrected, the system will be ready for live trading.
Requirements for Success:
The developer must not need extensive "babysitting" or basic education on the project.
Must be able to interpret the existing truth tables, rule sets, and logic models.
Must implement the "added guards" to fix the order execution logic.
5. Conclusions and Next Steps
Immediate Action: Ed will send a Non-Disclosure Agreement (NDA) / IP agreement to Sean.
Condition for Engagement: If Sean signs the IP agreement, further discussions will proceed.
Technical Resolution: Doug requires a developer who can specifically:
Eliminate ambiguity in state changes.
Implement added guards in the order execution logic.
Fix the false entry/exit anomalies described in the presentation.
Future Communication: Both parties agreed that a better communication system is needed to avoid lag and garbled audio before proceeding with detailed code review.
The— Put in the, um, in the description at freelancer and as people have bidded, and you were in the top 5, and so we're trying to figure out who can do this quickly because they know what they're doing. And so that's kind of hard to figure out when you've got the constraints of what we got here. So I'll do my best, uh, so I'm going to share screen.

And are you able to see that screen?

Okay, and you should see an email here. FLTQROEXFEEECSC solution. I've got my arrow up there. Can you see that okay? Okay. So that's for Freelancer TQR is my technology. It's called Theory of Quantitative Relativity, OEX is the order of execution. There's 3 components to the algorithm. Market situation, market strategy, and order execution component.

FEE is false entry and exits. CS is the cycle state solution. And, um, I'll start here. Let me know if this all comes up okay. So can you see 8VA? Performance summary? All right, so, so this is where we're at as of, uh, I don't know what the date this is, 6/11. Yeah, so— but we're running this consistently.

It's the algorithm is on a platform, uh, that's using TradingView. And that's been designed by a programmer. And so the algorithm's running 2 to 300 securities simultaneously. And this is a general representation. Nothing's changed because we haven't got the solution coded in. And, uh, the problem is is that I'm not a logic person.

I've got a law degree from University of Miami. And Ed is in electronics in power supply systems. So we need a logic expert. And—

So here we are. But, uh, the theory of the technology is, what I've done is, the TQR, or quantitative relativity, posits the physics of electronic exchange markets. So it operates based on what I posit to be the physics itself. And so you start off with the mathematical spaces, topology, and it operates at any timeframe and in any electronic exchange market.

So all 6 financial markets. It's been tested and the key is you can see is this outcome that's taken the time, the years to develop. 94% of daily P&L is unrelated to which way the market went. So it's noncorrelated to the markets. You understand what that means? Right. So if the theory is we've proven the theory to be correct, we've traded it real money, we've made money, we're automating it.

So we can scale. And the issue is, in the logic sequencing, and specifically you see here, it's efficiency. And efficiency if everything's correct, you got something, I don't know what it is, the efficiency is important. And that's because we have a nonlinear component built on the linear component.

And if you know who, you know who Paul Wilmette is in London?

Hello? Do you know who Paul Wilmette is in London? Paul Wilmette?

I couldn't understand. Yeah, Paul Wilmette.

Okay. So he talks. About how 99% of the algorithms out there are linear versus nonlinear. And so this has a nonlinear component, which means that the system operates between 80 to 100 percent efficient. And the profit factor, therefore, corresponds. And the problem we have if you take down and if you look— I mean, slide this up so you see this gross profit number here.

And you see the losing— so what the system is consistently doing. Here, it made 328,000, but it only nets 136. And that's not TQR compliant. And the breakdown, the breakdown is in the logic. It's generating false entries and exits exactly

for what you put into your. Give me a second here and I'll pull up the—

pull up your bid.

There we go.

Ed Quants. Sean. Yeah, so did you write this or is this all AIassisted? Or when you wrote the bid, who wrote it? Who, AI, or together? Or— got it. So—

You say in the bid—

You say in the bid— let's see. I'll approach first test strategy testing the current state diagrams against the trade logs. To identify latent bottlenecks in transition overlaps. For refining— yeah, for refining the guard conditions and isolating each state. That is the core issue here. Have you used trade station before?

Okay, great. So from pending entry to risk neutral, I eliminate the ambiguity that leads to slippage or missed calls. Yes, slippage isn't the issue. And mistakes isn't the issue. The issue is filtering out the false entries and exits. Which have.

Consistently ran— Under the version of the algorithm that you see here, 8VA.

And it's showing up. Because it's not so much where you talk about comprehensive FSM map where every edge case is accounted for, supported by a battery of discrete state verification tests. Yeah, state verification or ambiguity in the conditions and events in the block logic defining each state. And defines exact triggers for every state change.

And that's exactly it. So that part of your— that part of your bid is what caught our attention. It wasn't the most succinctly put as others, but it got you into consideration here. So yeah, that 136,000 dollar net number you see up here, should be— yeah, should be somewhere around 260,000 dollars.

It should only give up no more than 20 percent

and I'll— the easiest. Way for me to explain it, if you come down here and you see how well— I don't know, can you see this distribution table okay? Right. So you see this down here. Worst 5,000. This— yeah, this— none of this in through here. Except for the— except for the hugging of the 0 percent line.

Because the drawdown on the system operates the nominal condition is no more than 2 percent. And then depending on volatility, it could be up to 5 percent. But it's. It's all within acceptable parameters from an industry standard. But it isn't representative of the efficiency of the algorithm that we've been able to do real time, real money, and with manual and semiautomated execution.

With a kill switch. And so we want it fixed before we launched. That's the bottom line. We want it fixed. And we haven't found anybody to do it so far. I've gone since last September, I have gone through a supposed AI guru in Philadelphia, then a PhD in math down in Palm Beach, and then a— I don't know what you want to call them, but he was— I'm a veteran and I attended a DAV, Disabled American Veterans, program for startup, veteran startup founders.

And I was introduced to him there. And he was with Techstars actually. And he wanted to crack at it. And he did a good job up to the point as with everybody else, that the logic. And then kind of wasn't able to close the deal.

So that's the— Which I guess you would call the metric description of the problem. Do you understand? Any questions?

You got it.

So let me get out of this and let me go back. Because I've got a— oh, shoot. Let's see. Set the email right there. There we go. Okay. So that was a summary. Now, I don't think you've seen anything including the pitch deck, correct? You haven't seen the prelaunch deck.

Hello?

Yeah.

You haven't seen the prelaunch deck, I presume. Oh, you saw this?

Can you hear us?

Oh. Okay. You want me to try calling you back? You know what, maybe like with cell phones where we got to start the call all over again every 5 or 10 minutes. I don't know. It's your call. I don't know. It could be a data thing.

Okay. You want to call us back? You want to call us back?

Yeah. Okay. That may help. Okay. So we're going to— we're going to hang up.

I don't know how to hang up.
[11:44 AM]SUMMARY
Meeting Minutes
1. Meeting Topic
Technical consultation regarding the optimization of the "FLTQROEXFEEECSC" algorithm (Theory of Quantitative Relativity) to eliminate false entries/exits and improve efficiency. The session involved a review of a freelancer's bid by the project owners, Sean and Ed.
2. Participants

Project Owners:Sean (Law degree, University of Miami) and Ed (Electronics/Power Supply Systems).
Freelancer:Identified as "Ed Quants" or "Sean" in the transcript context (the bidder).
3. Meeting Content Summary
3.1 Algorithm Overview and Current Status

Algorithm Name:FLTQROEXFEEECSC.
TQR:Theory of Quantitative Relativity (posits the physics of electronic exchange markets).
OEX:Order of Execution.
FEE:False Entries and Exits.
CS:Cycle State Solution.

Components:Market situation, market strategy, and order execution.
Platform:TradingView-based platform running 200-300 securities simultaneously.
Performance Metrics (as of 6/11):
Gross Profit: $328,000.
Net Profit: $136,000.
Target Net Profit: ~$260,000 (efficiency should allow keeping no more than 20% loss to overhead/false signals). * Drawdown: Nominal condition <2%, max up to 5% depending on volatility.

Key Characteristic:94% of daily P&L is non-correlated to market direction (nonlinear component operating between 80-100% efficiency).
3.2 Core Problem Identification

Issue:The algorithm is generatingfalse entries and exits, significantly reducing net profitability despite high gross profit.
Root Cause:Ambiguity in logic sequencing, specifically within the Finite State Machine (FSM). Issues include transition overlaps, undefined guard conditions, and ambiguous state verification tests.
Desired Outcome:Eliminate ambiguity in block logic defining each state, define exact triggers for every state change, and filter out false signals to restore expected efficiency.
3.3 Freelancer Bid Evaluation

Bidder Approach:The freelancer proposed testing current state diagrams against trade logs to identify latent bottlenecks in transition overlaps, refining guard conditions, and isolating each state.
Owner Feedback:
The owner explicitly stated that this specific approach ("refining guard conditions and isolating each state") was what caught their attention among other bids.

The owner clarified that slippage or general mistakes are not the primary issues; rather, it is the logical filtering of false entries/exits due to state ambiguity. * Previous attempts with an AI guru from Philadelphia, a PhD in Math from Palm Beach, and a Techstars-affiliated expert failed because they could not resolve the core logic issues.
3.4 Technical Discussion Points

Nonlinear vs. Linear:Reference made to Paul Wilmette (London), noting that 99% of algorithms are linear, whereas this system relies on nonlinear components for its edge.
Verification Needs:Emphasis on comprehensive FSM mapping where every edge case is accounted for, supported by discrete state verification tests.
Execution Context:The system currently operates with manual and semi-automated execution including a kill switch. The goal is to fix the logic before full automation launch.
4. Conclusions and Decisions

Selection Status:The freelancer ("Ed Quants"/"Sean") is being considered as the top candidate due to their accurate diagnosis of the problem (state diagram ambiguity and guard conditions) rather than generic solutions.
Immediate Action:The call ended abruptly due to technical connectivity issues (audio dropping/requiring restarts).
Next Step:The parties agreed that the freelancer should call the owners back to continue the discussion, likely to review the pre-launch deck and finalize details.
##5. Meeting Content Evaluation

Clarity of Problem Definition:High. The owners clearly distinguished between performance metrics (gross vs. net) and the technical root cause (logic/state machine ambiguity).
Alignment with Bidder:Strong alignment found between the owners' needs and the bidder's proposed methodology. This is a positive indicator for project success if the bidder can execute on the FSM refinement.
Process Efficiency:Low. The meeting concluded prematurely due to audio/technical failures, requiring a follow-up call. No final agreement or contract was signed during this session.'

