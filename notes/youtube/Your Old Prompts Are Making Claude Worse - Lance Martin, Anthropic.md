# Your Old Prompts Are Making Claude Worse - Lance Martin, Anthropic

**Channel:** AI Engineer  
**Duration:** ~63:53 (estimated from final caption timestamp; exact metadata unavailable)  
**URL:** https://www.youtube.com/watch?v=ys6YQ2yfBpM  
**Published:** Unavailable (not returned by oEmbed/transcript API)  
**Transcript Source:** English auto-generated captions (`en`), 1,968 segments  

> *Note on accuracy:* Based on auto-generated captions (e.g., "Claude" is occasionally transcribed as "Cloud"/"Claw", "Sonnet" as "Sonic", "Arize" as "arise", "METR" as "meter", and "Claude Managed Agents" as "Cloud Manage Agents"). All benchmarks and percentages below reflect the speaker's claims during the talk rather than independently verified facts.

---

## 🎯 Executive Synthesis

Lance Martin (Member of Technical Staff at Anthropic) explains why teams using frontier models often sit **inside** the cost–quality Pareto frontier rather than on it: minor prompt and harness misconfigurations silently waste tokens and degrade accuracy. He outlines five practical levers to "unhobble" frontier models: (1) auditing and stripping legacy prompt anti-patterns, (2) preserving strict-prefix prompt caching, (3) designing climbable, low-variance evals, (4) running train/test-split autonomous hill climbing for both quality and cost reduction, and (5) building recoverable, vault-secured harnesses for long-horizon agents ("decoupling the brain from the hands").

---

## 📝 Detailed Summary

### 1. The Pareto Frontier & Five Core Themes ([0:12]–[1:31])
* **Cost vs. Quality Illusion:** Teams assume better performance always costs more (e.g., moving from Haiku → Sonnet → Opus → Fable), but many apps sit *below* the Pareto frontier due to simple misconfigurations ([0:26]–[1:19]).

### 2. Theme 1: Audit Your Prompts ([1:32]–[5:28])
* **Prompt Debt:** Prompts accumulate legacy workarounds just like code—such as `"think step-by-step"`, verification rituals (`"double-check your work"`), thoroughness boosters (`"be maximally thorough"`), and forced scratchpads ([1:34]–[1:58]).
* **Why They Hurt Frontier Models:** Frontier models already decide when to think and naturally self-verify ([2:00]–[2:16]). Legacy boosters inflate token usage and cost, while **contradictory rules**—which older models ignored—actively confuse frontier models with strong instruction-following ([2:17]–[2:43]).
* **Tooling:** In Claude Code, run `/checkup prompt audit` (for local skills/prompts) or the `claude-api` prompt audit skill (for API-using codebases) to detect and remove these anti-patterns ([2:44]–[3:47]).
* **Benchmark Example:** On a synthetic 50-ticket customer support eval migrating from Opus 4.8 to Opus 5.5 with anti-patterns injected, running prompt audit further improved performance and reduced cost by removing token-wasting verification rituals and boosters ([3:49]–[5:27]).

### 3. Theme 2: Make Heavy Use of Prompt Caching ([5:30]–[8:44])
* **Economics of Multi-Turn Agents:** Agents repeat most of their context across turns. Cached tokens are billed at roughly **1/10th** the base token rate and are much faster ([5:39]–[6:13]).
* **Strict Prefix Matching:** Even a **single-byte change** in the prompt prefix invalidates the cache ([6:14]–[6:30]). Track cache hit rates in the Claude Console ([6:32]–[6:58]).
* **Recommended Prompt Ordering (Most Static → Most Dynamic):**
  1. System instructions & tools (cached globally across sessions)
  2. Memory / `CLAUDE.md` (cached per project)
  3. Session state (per session)
  4. Conversation messages (incremented each turn) ([7:00]–[7:19])
* **Impact:** Running Anthropic's API diagnostic skill on internal default eval harnesses uncovered up to **72% cost reductions** with no meaningful performance change simply by fixing broken prompt caching ([7:20]–[8:44]).

### 4. Theme 3: Good Eval Design ([8:45]–[11:45])
Because frontier models self-correct well, they can autonomously "hill climb" on a well-structured eval—but only if the eval is climbable ([9:02]–[9:31]). Four properties of a good eval:
1. **Model scaling:** Stronger models (Haiku → Sonnet → Opus) score higher ([10:01]–[10:06]).
2. **Thinking scaling:** Increasing effort/thinking improves score ([10:07]–[10:10]).
3. **Frontier headroom:** Not saturated (not full of impossible/ambiguous tasks masquerading as "20% headroom") ([10:11]–[10:52]).
4. **Low run-to-run variance** ([10:18]–[10:20]).
* **Tooling:** The `claude-api` `build eval` skill is trace-agnostic and walks you through inspecting raw traces, defining criteria, and sanity-checking graders ([10:53]–[11:45]).

### 5. Theme 4: Autonomous Hill Climbing (Quality & Cost) ([11:46]–[18:52])
* **The Overfitting Risk:** Letting an agent iterate on an eval often overfits to eval quirks (e.g., adding an OCR tool or phrasing tailored to benchmark examples that fails in production) ([12:13]–[13:26]).
* **Train/Test Split Guardrail:** The `claude-api` `hill climb` skill splits the eval into **train** and **test** sets. The agent only inspects failures on the *train* split, while both splits are scored each round—exposing overfitting early if train rises while test stays flat ([13:27]–[14:57]).
* **Quality Example:** On an eval built from Anthropic's API docs, the `claude-api` skill started at **66%**. Giving Claude Code access to the skill text and docs in a hill-climbing loop allowed it to autonomously diagnose failures and substantially raise performance ([14:58]–[16:28]).
* **Cost-Reduction Hill Climbing:** You can also instruct the hill climber to *hold performance at parity while minimizing cost* by searching model, effort level, and prompt combinations ([16:30]–[17:58]).
  * On the customer support benchmark, starting from Opus 4.8 High, it moved to Opus 5 Low, tried Sonnet 5 Low, and tuned the prompt—achieving a **~90% cost reduction** alongside a performance gain ([16:58]–[17:46]).
  * **Key Intuition:** A **stronger model at low effort** is often cheaper and better than a **weaker model at high effort**, because the smarter model solves the problem in far fewer thinking tokens ([18:21]–[18:48]).

### 6. Theme 5: Harnesses for Long-Horizon Agents ([18:53]–[24:13])
* **Expanding Task Horizons:** Referencing METR-style task-duration curves, autonomous work has progressed from ~4 minutes (Opus 3: chat/autocomplete) to 1–2 hours (2025: Claude Code), and now toward **1–2+ days** ([19:12]–[20:02]).
* **Claude Managed Agents ("Decoupling Brain from Hands"):**
  * **Brain (Agent Harness)** and **Hands (Sandboxes)** are separated so neither loses state if the other crashes overnight ([20:21]–[21:27]).
  * **Append-only Session Log:** Stored independently of both harness and sandbox, making long runs fully recoverable ([21:08]–[21:27]).
  * **Secret Vaults:** Claude never sees raw API keys or secrets directly; secrets live in vaults inside the tool layer so long-running agents can reference credentials without exposing them ([21:28]–[22:07]).

### 7. Q&A Highlights ([24:25]–[63:53])
* **Human-in-the-Loop Eval Design:** Humans must still supply "taste" (what matters) and inspect raw traces—Claude can scan traces to surface likely failures, but a human viewer step before promoting cases to an eval set is essential ([24:27]–[26:15], [42:25]–[44:02]).
* **Best Surface to Hill Climb:** Start with **prompts and skills** (tight coupling to output, small diffs, fast iteration) rather than full harness code, though prompts are also easiest to overfit ([26:37]–[28:28], [55:40]–[56:31]).
* **LLM-as-Judge Best Practices:** Prefer deterministic heuristics where possible; for open-ended text, write a rubric a human can grade first, use **binary pass/fail** (or pairwise comparisons) instead of noisy 0–10 scales, test across multiple models (e.g., Sonnet, Opus, Fable), and run replicates to verify low variance ([30:04]–[32:02], [33:44]–[34:36]).
* **Avoid Adversarial Sampling:** Don't build evals solely from one model's failure pockets ("jagged intelligence"); sample representative, hard production cases from first principles ([32:42]–[33:43]).
* **When Hill Climbing Stalls:** Convergence isn't guaranteed; often the final ~20% fails due to ambiguous instructions or faulty graders. The skill clusters stubborn failures to surface broken eval items ([36:39]–[37:57]).
* **Effort Guidance Without an Eval:** Start with a **frontier model at low effort** (e.g., Opus 5.5 low) and dial up only if needed, rather than defaulting to `max` effort ([38:46]–[41:51], [51:04]–[52:14]).
* **Context Engineering & RLM:** Inspired by Recursive Language Models (RLM), keeping context in an independent, queryable session-log object—rather than losing details during destructive compaction—greatly improves long-horizon reliability ([57:23]–[59:14]).
* **Production Outer Loop:** Use online evaluators on production traces to flag low-scoring runs, promote them into offline regression evals, and hill climb on them ([62:06]–[63:07]).

---

## 📚 Concepts and Terminology

* **Pareto Frontier (Cost vs. Quality):** The curve of optimal model/configuration choices where you cannot improve quality without increasing cost; misconfigurations place apps *inside* this curve.
* **Prompt Debt / Anti-patterns:** Legacy instructions (`"think step-by-step"`, `"double-check your work"`, `"be maximally thorough"`) that helped older models but waste tokens or confuse frontier models.
* **Prompt Caching (Prefix Match):** Reusing KV-cache computations for unchanged prompt prefixes across turns at ~1/10th token cost; any single-byte prefix change breaks the cache.
* **Hill Climbing (on Evals):** An iterative, autonomous loop where an agent modifies prompts, skills, or configs based on train-split failures to improve an eval score (or cut cost at parity).
* **Jagged Intelligence:** Phenomenon where models have uneven strengths and weaknesses, meaning failure cases sampled from one model may be trivially solved by another.
* **Decoupling Brain from Hands:** Architecture separating the reasoning harness ("brain"), execution sandbox ("hands"), append-only session log, and secret vaults for crash-recoverable long-running agents.

---

## 📌 Conclusion

Getting peak performance and economics from frontier models rarely requires exotic tricks—it comes from removing prompt debt, structuring prompts for strict-prefix caching, defaulting to smarter models at lower effort, and investing upfront in clean, low-variance evals with train/test splits so agents can safely hill climb in recoverable, vault-secured harnesses.
