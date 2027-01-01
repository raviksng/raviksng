### Hi, I'm Ravi

I am a technical product manager on AI platforms at AWS, with 10+ years of building products that developers and enterprises run at scale. My work spans AI infrastructure, analytics and data foundations, and fintech. In each of them I care most about developer experience: how easy the product is to pick up and use.

On my own time I build tools and micro-apps with coding agents for problems that annoy me. Every project published here is open source.

---

#### 1. PM OS · AI agent workflows for the product work that repeats, each with its own tests

- **Customer.** Product managers who do their daily work with AI coding agents. I am its first user.
- **Problem.** The same jobs keep coming back: answering customers' questions, turning interview notes into themes, pulling numbers that used to need SQL, and writing first-call decks for field teams. An agent can do each one, until a new model quietly makes one of them worse.
- **Insight.** A workflow on a model is like code on a library. An upgrade can break it without warning, so each workflow needs its own tests.
- **What I built.** One workflow for each job. The set works with Claude Code, Codex or any open agent harness, and it improves as I use it. Each workflow has its own tests: sample requests, each with what a correct answer must contain. When a new AI model comes out, the tests show me which workflows got worse, and I fix those.

Code: not public yet.

---

#### 2. [Twin](https://github.com/raviksng/twin) · persistent memory for coding agents

- **Customer.** Anyone who runs coding agents on several projects at once. I am its first user.
- **Problem.** A coding agent forgets everything when a chat ends, so each new chat starts with you explaining the project again. I had stopped restarting my laptop, because my open chats held context that existed nowhere else.
- **Insight.** A new chat does not need the project's history. It needs where things stand today, on one short page that a person can correct.
- **What I built.** After each chat, Twin writes a dated note and folds it into one current-state page per project. Every new chat starts with that page and my corrections, capped at 6,000 characters, which is under 1% of a 200,000-token context window. Notes that disagree wait on a "to settle" list for me. Twin holds 21 project records today and works with Claude Code.

[Repository](https://github.com/raviksng/twin)

---

#### 3. [Jharokha](https://github.com/raviksng/jharokha) · photo curation for any screen you own

- **Customer.** Any household with more photos than anyone will ever sort. Ours has tens of thousands, across phones and photo services.
- **Problem.** We take thousands of photos on a trip and never look at most of them again.
- **Insight.** Photos get seen when they turn up on screens you already look at, with no app to open. Guests look at some of those screens too. So curation is two jobs: choosing the good photos, and keeping private ones off shared screens.
- **What I built.** Ask for "12 photos of me and my wife" and get a short album from your own library. Each photo gets a room: Living Room, Bedroom, Both or None. Software can only make a photo more private, and a photo reaches the living room only after an owner marks it safe for guests. Search and face matching run on the household's own Mac.

[Repository](https://github.com/raviksng/jharokha)

---

#### 4. [Night Reader](https://github.com/raviksng/night-reader) · dark mode for any website, with a published test on 39 well-known sites

- **Customer.** Anyone who prefers dark mode and keeps landing on websites that do not have one.
- **Problem.** A dark-mode extension recolours every page you open, and some come out worse: harder to read, or slower. You find out one site at a time.
- **Insight.** Turning a page dark is easy. Knowing which pages you made worse is the hard part, and it takes measuring the same sites on every release, against the alternatives.
- **What I built.** It works in Chrome, Brave, Firefox and Safari. Its published test covers 39 well-known sites. Text became harder to read on 1 of the 39, against 5 for the Chrome Web Store's most installed dark-mode extension, at about a third of its processing work. The same test lists where Night Reader loses.

[Repository](https://github.com/raviksng/night-reader) · [Evaluation](https://github.com/raviksng/night-reader/blob/main/docs/EVALUATION.md) · [Chrome Web Store](https://chromewebstore.google.com/detail/ndlgkbkobclheajpbgkmomgfbjaeilic)

---

#### 5. [Beam](https://github.com/raviksng/beam) · a voice remote for the Apple TV, on the phone you never lose

- **Customer.** Anyone with an Apple TV who is tired of hunting for the remote. My wife and I are its first users.
- **Problem.** We kept losing the remote, reaching a show took about seven clicks, and asking Siri annoyed us more than it helped.
- **Insight.** The phone is never lost, and it already knows whose hand it is in. A remote on the phone can skip the two slowest steps: finding the remote and choosing a profile.
- **What I built.** Say "Dune in Netflix" and Beam wakes the Apple TV, opens the app and types the search. "My profile" picks the right person on each phone. It is a native iPhone app that talks to the Apple TV over home Wi-Fi, built on the open-source [itsytv-core](https://github.com/nickustinov/itsytv-core) package.

[Repository](https://github.com/raviksng/beam)

---

**Contributions to other open-source projects.** [Upstreamed a Spot-recovery fix to Apache Hadoop (HDFS)](https://aws.amazon.com/blogs/big-data/improved-scalability-and-resiliency-for-amazon-emr-on-ec2-clusters/#:~:text=We%20contributed%20this%20improvement%20back%20to%20the%20open-source%20community) with EMR engineers.

**More that I built**

- **Wedding archive viewer.** 16,745 pictures and 3,387 clips on one drive. Search "haldi" and get a curated set.
- **[FIREnough.](https://github.com/raviksng/firenough)** Works out your "enough number", the savings you need before work becomes optional, for India and US cities ranked side by side. [Live](https://enough-wheat.vercel.app/).
- **[basestation.](https://github.com/raviksng/basestation)** Make a fresh Mac feel like your old one from one command.
- **Dress Me.** What to wear today, from the 123 pieces I own.
- **deglare.** Removes canopy reflections from fixed-camera cockpit video.
- **Command center.** One board for decisions, agent jobs and missions.

---

For AI agents: the same facts, as plain text, are in [llms.txt](llms.txt).
