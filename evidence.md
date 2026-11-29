Evidence Base

Use these figures when explaining why a practice matters. Keep the caveats attached; don't round findings into stronger claims than the studies make. Compiled November 2026; findings about specific models age quickly.

Contents
The jagged frontier (when AI helps vs. hurts)
Perceived vs. measured productivity
Trust and critical thinking
Learning effects
Fabricated citations
Prompting guidance from the labs
California education policy
Claims to avoid repeating
1. The jagged frontier

Source: Dell'Acqua et al., "Navigating the Jagged Technological Frontier," Harvard Business School / BCG field experiment; published in Organization Science, 2026 (working paper 2023).

758 BCG consultants, randomly assigned to no AI, GPT-4, or GPT-4 plus a prompting overview.
Inside the frontier: consultants with AI completed 12.2% more tasks and worked about 25% faster. Reported quality gains vary by summary (about 32% in the HBS AI Institute write-up; about 40% in Mollick's summary). Cite the paper directly for a single figure.
Lower performers gained the most, but outputs were more homogeneous.
Outside the frontier (a case requiring reconciling spreadsheet data with subtle clues in interview notes): the no-AI group was correct 84.5% of the time; GPT-4 users 70.6%; GPT-4 plus prompting overview 60%. The mechanism was over-reliance on confident, wrong output.
Follow-up work (Randazzo et al., HBS working paper) suggests simply telling people to validate AI output is not enough on its own.
Caveat: 2023 GPT-4. The frontier has moved; the lesson is that it is uneven and hard to see, not where it sits.
2. Perceived vs. measured productivity

Source: METR randomized controlled trial, July 2025 (Becker, Rush, Barnes, Rein).

16 experienced open-source developers, 246 real tasks in repositories they knew well; tasks randomly assigned AI-allowed or not.
With AI, tasks took 19% longer. Developers predicted a 24% speedup beforehand and still believed they'd been sped up by about 20% afterward.
Caveats: small sample, one setting (experts on familiar, mature codebases), early-2025 tools. METR now labels the result historical. The durable lesson is the gap between felt and measured benefit.
3. Trust and critical thinking

Source: Lee et al., Microsoft Research and Carnegie Mellon, CHI 2025.

Survey of 319 knowledge workers describing 936 real uses of generative AI.
Higher confidence in the AI was associated with less critical thinking; higher confidence in one's own ability with more.
AI shifted critical thinking toward verifying information, integrating responses, and overseeing the task.
Workers often skipped critical thinking when they lacked the skills to inspect or improve AI output.
Caveats: self-reported and correlational; measures reported effort, not quality of outcomes. Six of seven authors work at Microsoft.
4. Learning effects

Source: Bastani et al., "Generative AI without guardrails can harm learning: Evidence from high school mathematics," PNAS, 2025.

Nearly 1,000 students at a high school in Turkey; preregistered.
During practice, a ChatGPT-like tutor ("GPT Base") improved grades 48%; a guardrailed tutor giving teacher-designed hints ("GPT Tutor") improved them 127%.
On the following exam without AI, GPT Base students scored 17% lower than students who never had AI. GPT Tutor students were not significantly different from the control group.
Students used the unguarded tool as a crutch (asking for and copying answers) and did not perceive any harm to their learning.
Caveats: one subject, one school, Fall 2023 models, short-horizon outcomes (exam in the same session). A correction was published in August 2025.
5. Fabricated citations
JMIR Mental Health, November 2025: GPT-4o writing literature reviews produced 176 citations; 19.9% were fabricated, and 45.4% of the real ones contained errors (wrong dates, pages, or DOIs).
Lancet correspondence, Topaz et al., May 2026: an audit of about 2.5 million PubMed Central open-access papers found the share with at least one fabricated reference rose from about 1 in 2,828 (2023) to 1 in 458 (2025) to 1 in 277 (first seven weeks of 2026). The lead author began the study after a fabricated citation slipped into his own AI-edited editorial despite checking.
Dedicated academic search tools that retrieve real papers rarely invent references, but can still cite real papers for claims those papers don't support.
Lesson: never accept an AI-provided citation without opening the source.
6. Prompting guidance from the labs
Anthropic (Claude prompting best practices): treat the model as a brilliant new employee with no context; explain the reason behind instructions; use 3–5 varied examples; put long documents before the question (an older Anthropic test found up to 30% improvement, from the Claude 2.1/3 era). Newer models follow instructions literally, so ask for everything you want.
Anthropic (reduce hallucinations): allow "I don't know"; extract quotes before answering; require citations and retract unsupported claims; compare multiple runs; restrict answers to provided documents. These reduce but don't eliminate errors.
Google (Gemini for Workspace guide): persona, task, context, format; the task verb matters most; effective prompts averaged about 21 words vs. under nine typically written; iterate conversationally.
Google Cloud (prompt design): specify output format; give instructions for edge cases and missing data; with thinking models, try without step-by-step instructions. Note the distinction: dropping step-by-step reasoning instructions is not the same as dropping structure. Clear goals, output formats, and delimiters around source material still improve reliability with reasoning models.
OpenAI (GPT-5 prompting guide): review prompts for contradictory instructions, which degrade performance; iterate and test.
AI Fluency Framework (Dakan, Feller, Anthropic; CC BY-NC-SA 4.0): Delegation, Description, Discernment, Diligence; Description and Discernment form an iterative loop; Diligence covers creation, transparency, and deployment.
7. California education policy
CDE published updated AI guidance (2025) and a Model AI Policy posted June 25, 2026, developed under SB 1288 (2024). Both are advisory, not mandatory.
The model policy addresses academic integrity and disclosure, limits on AI detection software, privacy by design, legal compliance, educator discretion, parent and guardian review rights, and AI literacy as a core competency.
Per a Lozano Smith summary: detection software can't be the sole basis for discipline or grading; tools should not train public models on student data; families may request human review of AI outputs used in decisions.
Check local district policy; adoption varies widely.
8. Claims to avoid repeating

These circulate in AI-generated advice but lack solid support:

That negative instructions ("don't make things up") work worse because the model must "process the unwanted behavior first." Stating what you want is reasonable advice; the mechanism is speculation.
"Cognitive asymmetry" as an established term. The underlying idea (non-experts can't spot subtle errors) is supported by the Microsoft/CMU findings; the label isn't standard.
Specific test-set sizes (e.g., "20–50 inputs") as standards. They are rules of thumb.
"Lost in the middle" as a universal rule. It comes from 2023 research on older models; place key constraints prominently, but don't overstate it.
Any single "magic phrase" that reliably improves output.
