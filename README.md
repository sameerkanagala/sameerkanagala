### Hi, I'm Sameer 👋

I'm a product and engineering leader, most recently VP of AI-enabled enterprise systems. I build working proofs of concept for one question that keeps coming up wherever AI touches consequential decisions:

**When can you trust AI to decide, when does a person need to, and can you prove later what happened?**

---

### 🧭 What I like to build

- **Human-in-the-loop systems** where the owner of the program decides where automation stops, and can move that line.
- **Policy as configuration.** Rules, thresholds and escalation paths are settings that can be reviewed and versioned, not buried in code.
- **Verifiable records.** Signed, tamper-evident evidence of what a system was working from when it acted.
- **Deterministic guardrails where the rules are strict, AI where judgment helps.**
- **Honest demos.** I say what's simulated, what isn't recorded yet, and what production would need.
- **Proofs of concept built properly from the start:** tests, CI, least-privilege access and separate environments.

---

### 🚀 Selected projects

#### Astronaut Selection Platform

*When should a person decide?*

[About](https://astronaut.leadng.app/about) · [Design spec](https://astronaut.leadng.app/about#architecture) · [Live interactive demo](https://astronaut.leadng.app)

A human-in-the-loop evaluation platform, shown with fictional astronaut candidates. The same pattern fits scholarships, grants or clinical trials.

- Uncertainty, not the score, decides whether a case is automated, reviewed or escalated.
- Every run carries a signed decision receipt that fingerprints the build, the policy, the rubric and each application.
- Personal details are redacted before scoring.

*The public version uses fixed scoring rules and simulated reviewers so that results are reproducible.*

#### Accountable Agent

*Can an agent back up what it tells you?*

[About](https://accountable-agent-production.up.railway.app/#about) · [Code](https://github.com/sameerkanagala/accountable-agent) · [Live interactive demo](https://accountable-agent-production.up.railway.app)

An agent that answers from changing rules and live data, shown as a help assistant for a fictional airline. The same pattern fits benefits, insurance or HR policy.

- Every answer cites the exact rule and version it used. If its search is out of date, it can hold the answer instead of guessing.
- Every answer, and every refusal, carries a signed receipt that anyone can check in their browser.
- The agent holds no signing keys. A separate service checks each answer again before signing it.

*The public version uses a fixed rules engine instead of an AI model, and the fares and rule changes are simulated.*

---

### 📫 Get in touch

[LinkedIn](https://www.linkedin.com/in/sameerkanagala)
