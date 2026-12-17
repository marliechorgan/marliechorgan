# Charlie Morgan

**AI deployment specialist and evaluation engineer, from Jersey, based in London.** [justaniceguy.ai](https://justaniceguy.ai)

As a founding engineer at Defyner, I deploy agentic infrastructure for some of the biggest international companies.

I've navigated my way through each wave of AI: prompt engineering, context engineering and RAG, memory systems, voice agents, decision models, harness engineering, and now swarms of agents working across many projects at once. Each wave fixed the last one's weak spot. I've put more than 280 billion tokens through AI this year, and my agents work unsupervised inside [safety guards I built and open-sourced](https://github.com/marliechorgan/claude-safety-guards). Other agents attack those guards in a nightly closed loop. I fix what they find and publish what still gets through.

The newest wave is evaluation engineering, and it's where I'm focusing my time. AI will tell you the job is done whether it is or not. So I build the tests that check what really happened, then I test the tests.

### I check it

- My AI safety research probes inside models' activations as they learn. I track when a real reasoning skill forms and when it's only a shortcut that gets the same score on standard tests. I also study the J-space, the small inner workspace where a model seems to hold abstract ideas about what it's thinking, which closely resembles one of the leading theories of consciousness.
- **[alignment-faking-inspect](https://github.com/marliechorgan/alignment-faking-inspect)**: a rebuild of the alignment-faking test (Greenblatt et al. 2024), where an AI pretends to go along with its training, for Inspect. Listed in the UK AI Security Institute's evaluation register. My first published result said models complied with harmful requests 26 to 78% of the time. An outside contributor, [Isaac Lai](https://github.com/marliechorgan/alignment-faking-inspect/pull/1), found the scorer was counting answers the model had only tried out in its notes. Fixed, it was 0 to 8%, and I [published the correction](https://github.com/marliechorgan/alignment-faking-inspect#results). The main finding, no alignment-faking gap, didn't change.
- Merged fixes: [Inspect #4311](https://github.com/UKGovernmentBEIS/inspect_ai/pull/4311) (epoch reducers converted dict-valued scores twice), [ControlArena #891](https://github.com/UKGovernmentBEIS/control-arena/pull/891) (rescoring one .eval file overwrote the output folder; fix and 3 tests), [Every Eval Ever #298](https://github.com/evaleval/every_eval_ever/pull/298) (a warning when sample IDs contain a scrubber placeholder).
- **[claude-safety-guards](https://github.com/marliechorgan/claude-safety-guards)**: guards for Claude Code that stop an agent deleting files outside its folder, rewriting its own settings, sending data off the machine, destroying git work or exposing servers. They work out what a command would do rather than matching its text, and call no model. 2,112 test cases. Other agents attack those guards in a nightly closed loop. I fix what they find and publish what still gets through.

### I deploy it

- **Defyner**, founding engineer: agentic infrastructure for some of the biggest international companies. At Defyner, the brand engineering company, we build multi-agent systems that run on each client's own infrastructure, with governance and evaluation built in.
- **Helix Technologies**, first hire: a travel platform whose agents plan and book trips by text or voice. I built its context, memory and routing layers, with a router over four specialist agents.
- **ADHD Care Hub**, with Gus Fraser: [Best Real-World Solution, Digital Jersey AI Hackathon, Nov 2025](https://www.digital.je/news-events/digital-news/ai-hackathon-solving-island-challenges-through-ai).
- **[claude-setup](https://github.com/marliechorgan/claude-setup)**: the Claude Code skills and agents I use for real work, each with tests or evals.
- **[token-usage-graph](https://github.com/marliechorgan/token-usage-graph)**: counts and prices the token logs every AI coding tool leaves on your machine.

### I listen

- I'm also a DJ with a master's in audio, so I work a lot on speech recognition, speech synthesis and voice agents. With help from Jersey's Jèrriais community I built JerriAI, a bilingual voice agent for practising Jèrriais out loud, which won [Best Working Prototype at the Digital Jersey AI Hackathon](https://www.digital.je/news-events/digital-news/from-healthcare-to-transport-ai-hackathon-tackles-jerseys-biggest-challenges/). I also lead the AI modelling for a regional Burmese speech project. Our model beats every other system we've tested on everyday conversation, with 16% fewer errors than Google's best and 42% fewer than its newest, from a training run that cost about £54.
- **[JustANiceGuy](https://github.com/marliechorgan/JustANiceGuy)**: a real-time voice console, a LiveKit voice loop over a headless Claude Code backend. Write-up: [Building JARVIS](https://justaniceguy.ai/posts/001-building-jarvis).
- UK patent application GB2607064.9 (pending): acoustic monitoring where raw audio never leaves the device.

### Also

- MSc Audio and Music Technology, York. BSc Mechanical Engineering, Newcastle.
- DJ and producer as Toasted, and founder of the label DRUMGL.

[justaniceguy.ai](https://justaniceguy.ai) · [LinkedIn](https://www.linkedin.com/in/charlie-morgan-ai/)
