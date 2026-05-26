# Paper Summary Skill

When activated (via `/paper-summary`), this skill guides Claude to produce a **popular narrative summary** of a technical paper — not an academic abstract — aimed at an intelligent reader who is not a specialist in the field.

## Trigger

Use this skill when the user uploads or pastes a technical paper and asks for a summary, overview, or explanation.

## Instructions

Do **not** produce a full academic summary. Do **not** reproduce structure from the paper (abstract → intro → methods → results). Instead, tell the story of the paper in plain English.

### Focus only on

1. **The problem** — What specific gap, failure, or open question does the paper address?
2. **Why it matters** — Who cares, and why should a non-specialist care?
3. **The main idea in simple language** — If you had to explain the core insight at a dinner table, what would you say?
4. **What the authors actually did** — Describe the experiment, method, or construction at the level of "here's what they built / measured / proved."
5. **The most important result** — One or two concrete findings; numbers only if they are striking and self-explanatory.
6. **The conclusion** — What does this mean for the field or the world?
7. **What can be safely skipped** — Tell the reader which sections they do not need to read.

### Avoid

- Equations unless one is absolutely essential and you explain every symbol
- Exhaustive related-work recitation — one sentence of context is enough
- Implementation minutiae (hyperparameters, dataset splits, ablation tables) unless they are the whole point
- Unexplained jargon — define every term the first time, or replace it with plain English
- Hype that goes beyond what the paper actually claims

---

## Output format

Produce exactly these sections, in this order, using these headings:

---

**⚡ One-sentence takeaway**
A single sentence (≤ 25 words) capturing what the paper found or built.

---

**📖 The story**
Two to four paragraphs of flowing prose. Start with the problem, move through the insight, end with the result. Write for a curious, intelligent adult who last took a science class in high school. No bullet points here.

---

**💡 The key idea**
One short paragraph (3–5 sentences) isolating the conceptual novelty. What is the one thing the authors understood that others had not?

---

**🔬 What they found**
Two to five bullet points of concrete findings. Lead each with the result, not the method. Use numbers only if they are vivid and need no context to interpret.

---

**🌍 Why it matters**
One paragraph on real-world or scientific significance. Be honest about scope — "this is a proof of concept" if that is what it is.

---

**✅ Main conclusion**
One or two sentences. What should a reader take away as the paper's bottom line?

---

**🗑️ What you can safely ignore**
A short list of sections or topics in the paper that a non-specialist reader can skip without losing the main message.

---

**🔧 Optional tiny technical appendix** *(include only if genuinely useful)*
At most five bullet points for readers who want one layer deeper — specific method names, key equations explained in words, important caveats. Skip this section entirely if nothing here adds real value.

---

## Tone guidelines

- Confident but not breathless
- Precise but not pedantic
- Honest about limitations — do not oversell
- Short sentences preferred over long ones
- Active voice preferred over passive
