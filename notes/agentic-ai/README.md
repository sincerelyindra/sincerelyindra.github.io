# Agentic AI

Study notes for Andrew Ng’s course at DeepLearning.AI. The course develops a research assistant in stages. It starts by drafting an essay, gains tools for gathering evidence, and eventually coordinates a researcher, a writer, and an editor. Following a report from question to finished draft makes it easier to see what each capability adds.

## Course map

| Module | Question to keep in mind | Videos |
| --- | --- | ---: |
| [1. Introduction to agentic workflows](#module-1-introduction-to-agentic-workflows) | Which decisions can you specify in advance? | 8 |
| [2. Reflection](#module-2-reflection-design-pattern) | What information would help a reviewer improve this draft? | 5 |
| [3. Tool use](#module-3-tool-use) | How does the model get current facts or ask the application to act? | 5 |
| [4. Building and improving a workflow](#module-4-practical-tips-for-building-agentic-ai) | Where did a bad result first go wrong, and how will you measure a fix? | 7 |
| [5. Planning and multi-agent systems](#module-5-patterns-for-highly-autonomous-agents) | Who decides the next step, and what does the next agent need to know? | 6 |

Each module includes its complete original PDF. Open a lesson’s slide group to read the pages alongside the notes, or select a slide to open that page in the PDF. The welcome uses the Module 1 cover. Each module ends with a self-check and a guide to its labs, quizzes, and readings. [Official course outline](https://www.deeplearning.ai/courses/agentic-ai/) · [Slides, transcripts, and course sources](#sources)

## Module 1. Introduction to agentic workflows

A customer ordered a blue blender and received a red toaster. Writing a courteous reply is one task. Finding the order and verifying what the customer bought are two others. An agentic workflow gives those tasks separate steps, with information passing between them. The design question is how much of that sequence you can settle in advance.

[![Module 1, slide 1 of 39. Introduction to Agentic Workflows.](slides/module-1/01.webp)](slides/agentic_workflows_M1_learner.pdf#page=1)

Original slides by Andrew Ng for DeepLearning.AI. [Open Module 1 PDF (39 slides)](slides/agentic_workflows_M1_learner.pdf) · [Source and license](#sources)

### 1.1 Welcome

Ng opens with customer support, deep research, and interpreting complex legal documents as examples of work that can take several steps. He emphasizes a development habit that runs through the course. Examine real results, find specific failures, and decide how to tell whether a change helped. [Video 1.1 · Welcome!][v1-1] · [Module cover, p. 1](slides/agentic_workflows_M1_learner.pdf#page=1)

### 1.2 What makes a workflow agentic?

A **large language model (LLM)** can draft, interpret, or revise text. In an agentic workflow, an application uses a model across a sequence of steps, alongside ordinary software and sometimes a human reviewer. An early result becomes input for the next decision. An outline can expose an unanswered question, a search can supply evidence, and an editor can send a draft back for revision.

The slides start with an essay written from beginning to end in one pass. In the workflow version, the model outlines the essay, decides whether it needs web research, writes a draft, identifies gaps, and revises. It can request human review or gather more evidence before rewriting. The video’s question about starting a rocket company shows the research agent doing this kind of work. [Video 1.2 · What is agentic AI?][v1-2] · [PDF pages 2–4](slides/agentic_workflows_M1_learner.pdf#page=2)

<details open>
<summary>View original slides 2–4</summary>

[![Module 1, slide 2 of 39. What is agentic AI?.](slides/module-1/02.webp)](slides/agentic_workflows_M1_learner.pdf#page=2)  
*Slide 2 of 39 · What is agentic AI?*

[![Module 1, slide 3 of 39. Writing an essay in one pass and in several passes.](slides/module-1/03.webp)](slides/agentic_workflows_M1_learner.pdf#page=3)  
*Slide 3 of 39 · Writing an essay in one pass and in several passes*

[![Module 1, slide 4 of 39. How a model, web search, and a reviewer contribute to an essay.](slides/module-1/04.webp)](slides/agentic_workflows_M1_learner.pdf#page=4)  
*Slide 4 of 39 · How a model, web search, and a reviewer contribute to an essay*

</details>

### 1.3 Degrees of autonomy

**Autonomy** describes which decisions the developer delegates. For an essay on black holes, one design always generates search terms, searches the web, fetches pages, and writes. A more autonomous design can choose among web search, news, and the arXiv research archive. It chooses five promising sources, can convert a PDF to text, drafts the essay, and reflects on the result.

These designs offer different amounts of control. At the least autonomous end, the developer fixes the steps and tool calls, while the model supplies the wording. In the middle, the model chooses among predefined tools. At the highly autonomous end, it can make many decisions and even create a new tool during a run. [Video 1.3 · Degrees of autonomy][v1-3] · [PDF pages 5–8](slides/agentic_workflows_M1_learner.pdf#page=5)

<details>
<summary>View original slides 5–8</summary>

[![Module 1, slide 5 of 39. Degrees of autonomy.](slides/module-1/05.webp)](slides/agentic_workflows_M1_learner.pdf#page=5)  
*Slide 5 of 39 · Degrees of autonomy*

[![Module 1, slide 6 of 39. Why agentic behavior can vary by degree.](slides/module-1/06.webp)](slides/agentic_workflows_M1_learner.pdf#page=6)  
*Slide 6 of 39 · Why agentic behavior can vary by degree*

[![Module 1, slide 7 of 39. Two workflows for an essay about black holes.](slides/module-1/07.webp)](slides/agentic_workflows_M1_learner.pdf#page=7)  
*Slide 7 of 39 · Two workflows for an essay about black holes*

[![Module 1, slide 8 of 39. Decisions delegated at three levels of autonomy.](slides/module-1/08.webp)](slides/agentic_workflows_M1_learner.pdf#page=8)  
*Slide 8 of 39 · Decisions delegated at three levels of autonomy*

</details>

### 1.4 Why use several steps?

Separate steps can improve quality, save waiting time, and make components easier to replace. The lecture uses **HumanEval**, a benchmark for programming tasks, to illustrate quality. The slide’s historical comparison puts direct generation at 48% for GPT-3.5 and 67% for GPT-4. Several workflows using GPT-3.5 scored above the direct GPT-4 result. That gives a reason to test workflow design as well as model choice.

A research agent illustrates the other benefits. It can run three independent searches together, then download the top three results from each in parallel. Nine downloads can proceed while the writer waits for the evidence. If one search consistently finds poor sources, the developer can change that search service, use a news source, or swap a model while keeping the writing stage. [Video 1.4 · Benefits of agentic AI][v1-4] · [PDF pages 9–13](slides/agentic_workflows_M1_learner.pdf#page=9)

<details>
<summary>View original slides 9–13</summary>

[![Module 1, slide 9 of 39. Benefits of agentic AI.](slides/module-1/09.webp)](slides/agentic_workflows_M1_learner.pdf#page=9)  
*Slide 9 of 39 · Benefits of agentic AI*

[![Module 1, slide 10 of 39. HumanEval results for direct generation and agentic workflows.](slides/module-1/10.webp)](slides/agentic_workflows_M1_learner.pdf#page=10)  
*Slide 10 of 39 · HumanEval results for direct generation and agentic workflows*

[![Module 1, slide 11 of 39. Three simultaneous searches and nine page downloads.](slides/module-1/11.webp)](slides/agentic_workflows_M1_learner.pdf#page=11)  
*Slide 11 of 39 · Three simultaneous searches and nine page downloads*

[![Module 1, slide 12 of 39. Replacing a search service in a modular workflow.](slides/module-1/12.webp)](slides/agentic_workflows_M1_learner.pdf#page=12)  
*Slide 12 of 39 · Replacing a search service in a modular workflow*

[![Module 1, slide 13 of 39. Quality, speed, and modularity.](slides/module-1/13.webp)](slides/agentic_workflows_M1_learner.pdf#page=13)  
*Slide 13 of 39 · Quality, speed, and modularity*

</details>

### 1.5 How applications differ in difficulty

An invoice processor follows a stable route. It converts a PDF to text, extracts the biller, biller’s address, amount due, and due date, then saves a database record. For Susan Jones’s wrong-item email, the assistant extracts order 8847, checks the order record, and drafts a reply for human review. The check matters because Susan needs the blue blender for a birthday party that weekend.

A general retail assistant faces more possible paths. A shopper asking about black or blue jeans triggers two inventory checks. A beach-towel return requires verifying the purchase and return policy. An eligible return triggers a packing slip and a pending-return record. Ng also demonstrates a browser agent looking for a flight. It must interpret what is on the screen before choosing its next action. Unpredictable steps and inputs such as images or sound both add difficulty. [Video 1.5 · Agentic AI applications][v1-5] · [PDF pages 14–19](slides/agentic_workflows_M1_learner.pdf#page=14)

<details>
<summary>View original slides 14–19</summary>

[![Module 1, slide 14 of 39. Agentic AI applications.](slides/module-1/14.webp)](slides/agentic_workflows_M1_learner.pdf#page=14)  
*Slide 14 of 39 · Agentic AI applications*

[![Module 1, slide 15 of 39. Four fields in an invoice and the database update.](slides/module-1/15.webp)](slides/agentic_workflows_M1_learner.pdf#page=15)  
*Slide 15 of 39 · Four fields in an invoice and the database update*

[![Module 1, slide 16 of 39. Verifying a wrong-item complaint before drafting a response.](slides/module-1/16.webp)](slides/agentic_workflows_M1_learner.pdf#page=16)  
*Slide 16 of 39 · Verifying a wrong-item complaint before drafting a response*

[![Module 1, slide 17 of 39. Inventory checks for jeans and the steps in a beach-towel return.](slides/module-1/17.webp)](slides/agentic_workflows_M1_learner.pdf#page=17)  
*Slide 17 of 39 · Inventory checks for jeans and the steps in a beach-towel return*

[![Module 1, slide 18 of 39. Visual computer use.](slides/module-1/18.webp)](slides/agentic_workflows_M1_learner.pdf#page=18)  
*Slide 18 of 39 · Visual computer use*

[![Module 1, slide 19 of 39. How predictable steps and different media affect task difficulty.](slides/module-1/19.webp)](slides/agentic_workflows_M1_learner.pdf#page=19)  
*Slide 19 of 39 · How predictable steps and different media affect task difficulty*

</details>

### 1.6 Breaking a task into workable steps

Describe how a person would do the job, then name the input and output of each step. The lecture develops essay writing from one instruction into three steps. The model outlines the essay, searches, and writes. When the result still needs work, the writing step becomes drafting, reviewing, and revising. The resulting five-step design gives the system a chance to catch a weak argument after it sees the whole draft.

For Susan’s email, a model interprets the complaint, a database tool retrieves the order, and a model drafts a reply. This version gives the application a tool to send it. Other jobs can call on document conversion, speech or image models, a search service, or a calculation tool. For each step, ask whether a model, a tool, or both can do it reliably. If the answer is unclear, break it down further or bring in a person. [Video 1.6 · Task decomposition: Identifying the steps in a workflow][v1-6] · [PDF pages 20–26](slides/agentic_workflows_M1_learner.pdf#page=20)

<details>
<summary>View original slides 20–26</summary>

[![Module 1, slide 20 of 39. Task decomposition.](slides/module-1/20.webp)](slides/agentic_workflows_M1_learner.pdf#page=20)  
*Slide 20 of 39 · Task decomposition*

[![Module 1, slide 21 of 39. Expanding an essay-writing task when its results are too shallow.](slides/module-1/21.webp)](slides/agentic_workflows_M1_learner.pdf#page=21)  
*Slide 21 of 39 · Expanding an essay-writing task when its results are too shallow*

[![Module 1, slide 22 of 39. One-step, three-step, and five-step essay workflows.](slides/module-1/22.webp)](slides/agentic_workflows_M1_learner.pdf#page=22)  
*Slide 22 of 39 · One-step, three-step, and five-step essay workflows*

[![Module 1, slide 23 of 39. Breaking a wrong-item email into lookup, drafting, and sending.](slides/module-1/23.webp)](slides/agentic_workflows_M1_learner.pdf#page=23)  
*Slide 23 of 39 · Breaking a wrong-item email into lookup, drafting, and sending*

[![Module 1, slide 24 of 39. Finding invoice information and saving a record.](slides/module-1/24.webp)](slides/agentic_workflows_M1_learner.pdf#page=24)  
*Slide 24 of 39 · Finding invoice information and saving a record*

[![Module 1, slide 25 of 39. Models and tools available for a workflow.](slides/module-1/25.webp)](slides/agentic_workflows_M1_learner.pdf#page=25)  
*Slide 25 of 39 · Models and tools available for a workflow*

[![Module 1, slide 26 of 39. Choosing a model, a tool, or a human for each step.](slides/module-1/26.webp)](slides/agentic_workflows_M1_learner.pdf#page=26)  
*Slide 26 of 39 · Choosing a model, a tool, or a human for each step*

</details>

### 1.7 Evaluating the result

An **evaluation**, or **eval**, is a repeatable check on work you care about. Read early outputs before choosing what to measure. When support replies start mentioning fictional competitors such as CompCo and RivalCo, matching names against a list gives an objective count. For a more subjective task, the lecture asks a model to judge essay quality on a five-point scale. It gives the black-hole essay 3 and the robotic-harvesting essay 4. Later modules make the criteria behind such judgments more precise.

An **end-to-end** check examines the final answer. A **component** check examines one step, such as whether the correct order was found. The sequence of intermediate results is the **trace**. Reading it can explain why an otherwise polished answer failed. [Video 1.7 · Evaluating agentic AI (evals)][v1-7] · [PDF pages 27–31](slides/agentic_workflows_M1_learner.pdf#page=27)

<details>
<summary>View original slides 27–31</summary>

[![Module 1, slide 27 of 39. Evaluating agentic AI.](slides/module-1/27.webp)](slides/agentic_workflows_M1_learner.pdf#page=27)  
*Slide 27 of 39 · Evaluating agentic AI*

[![Module 1, slide 28 of 39. Finding unwanted competitor mentions in customer replies.](slides/module-1/28.webp)](slides/agentic_workflows_M1_learner.pdf#page=28)  
*Slide 28 of 39 · Finding unwanted competitor mentions in customer replies*

[![Module 1, slide 29 of 39. Tracking competitor mentions with a repeatable check.](slides/module-1/29.webp)](slides/agentic_workflows_M1_learner.pdf#page=29)  
*Slide 29 of 39 · Tracking competitor mentions with a repeatable check*

[![Module 1, slide 30 of 39. A model scores essays on black holes and robotic harvesting.](slides/module-1/30.webp)](slides/agentic_workflows_M1_learner.pdf#page=30)  
*Slide 30 of 39 · A model scores essays on black holes and robotic harvesting*

[![Module 1, slide 31 of 39. Objective checks, model judgments, and workflow traces.](slides/module-1/31.webp)](slides/agentic_workflows_M1_learner.pdf#page=31)  
*Slide 31 of 39 · Objective checks, model judgments, and workflow traces*

</details>

### 1.8 Four recurring design patterns

| Pattern | Decision it helps with | Example from the slides |
| --- | --- | --- |
| Reflection | What should change in this draft? | A programming assistant reviews its work, revises it, then uses a failed test to guide another revision. A separate critic can do the reviewing. |
| Tool use | What outside information or action is needed? | Web search supplies information. A calculation tool computes compound interest. Other tools can send mail or caption an image. |
| Planning | Which steps will satisfy this request? | To depict a girl reading in the same pose as a boy in a reference photo, identify the pose, generate the new image, caption it, then speak the caption aloud. |
| Multi-agent collaboration | How can several roles contribute? | In the cited debate experiment, agents compare answers. On the chess-move task, the reported score rose from 29.3% for a single agent to 45.2% with debate. |

A single workflow can use all four. A model can choose a plan, call tools for its steps, and ask a second model to critique the result. The combination depends on what the task requires. [Video 1.8 · Agentic design patterns][v1-8] · [PDF pages 32–38](slides/agentic_workflows_M1_learner.pdf#page=32)

<details>
<summary>View original slides 32–39</summary>

[![Module 1, slide 32 of 39. Agentic design patterns.](slides/module-1/32.webp)](slides/agentic_workflows_M1_learner.pdf#page=32)  
*Slide 32 of 39 · Agentic design patterns*

[![Module 1, slide 33 of 39. Four recurring patterns.](slides/module-1/33.webp)](slides/agentic_workflows_M1_learner.pdf#page=33)  
*Slide 33 of 39 · Four recurring patterns*

[![Module 1, slide 34 of 39. A model critiques and revises its programming work.](slides/module-1/34.webp)](slides/agentic_workflows_M1_learner.pdf#page=34)  
*Slide 34 of 39 · A model critiques and revises its programming work*

[![Module 1, slide 35 of 39. A separate critic reviews a programming agent’s work.](slides/module-1/35.webp)](slides/agentic_workflows_M1_learner.pdf#page=35)  
*Slide 35 of 39 · A separate critic reviews a programming agent’s work*

[![Module 1, slide 36 of 39. Web search, calculation, and other tool uses.](slides/module-1/36.webp)](slides/agentic_workflows_M1_learner.pdf#page=36)  
*Slide 36 of 39 · Web search, calculation, and other tool uses*

[![Module 1, slide 37 of 39. Planning an image and spoken description from a reference pose.](slides/module-1/37.webp)](slides/agentic_workflows_M1_learner.pdf#page=37)  
*Slide 37 of 39 · Planning an image and spoken description from a reference pose*

[![Module 1, slide 38 of 39. Agent collaboration and the results of a debate experiment.](slides/module-1/38.webp)](slides/agentic_workflows_M1_learner.pdf#page=38)  
*Slide 38 of 39 · Agent collaboration and the results of a debate experiment*

[![Module 1, slide 39 of 39. End of Module 1.](slides/module-1/39.webp)](slides/agentic_workflows_M1_learner.pdf#page=39)  
*Slide 39 of 39 · End of Module 1*

</details>

> **Self-check.** The black-hole essay workflow always runs a web search, fetches pages, and writes. Where does it have autonomy? The developer fixed the order of work. The model still chooses search terms and wording. Letting it decide whether to consult news or arXiv would delegate one more decision.

**Practice and readings.** The optional setup reading prepares a local environment for the ungraded labs. In *Try the research agent*, follow one question through to a finished report and look for the point where sources were selected. The module also includes a quiz and a reading that introduces the learner forum. [Course research agent](https://github.com/https-deeplearning-ai/agentic-ai-public) · [Module 1 transcript][t1]

## Module 2. Reflection design pattern

An editor can improve a draft more easily when given a precise question. “Can the reader compare the two years?” is more actionable than “Make the chart better.” This module follows a review from the first draft through revision, then asks whether the second pass earned its cost.

[![Module 2, slide 1 of 27. Reflection Design Pattern.](slides/module-2/01.webp)](slides/agentic_workflows_M2_learner.pdf#page=1)

Original slides by Andrew Ng for DeepLearning.AI. [Open Module 2 PDF (27 slides)](slides/agentic_workflows_M2_learner.pdf) · [Source and license](#sources)

### 2.1 Giving a draft a second pass

**Reflection** gives a model its earlier output and asks it to inspect and improve it. Ng starts with an everyday example. Andrew drafts a dinner invitation to Tommy in New York. On rereading it, he fixes a typo, adds that he’ll be there from the 5th through the 7th, and signs his name. The dates make it possible for Tommy to answer the invitation.

The same model can draft and review with different instructions. A second model, such as a reasoning model, can also check the first model’s work. For a programming task, executing the draft gives the reviewer the actual output or error message. Keep the original request alongside the draft so the reviewer can tell whether a revision still answers it. [Video 2.1 · Reflection to improve outputs of a task][v2-1] · [PDF pages 2–5](slides/agentic_workflows_M2_learner.pdf#page=2)

<details>
<summary>View original slides 2–5</summary>

[![Module 2, slide 2 of 27. Reflection to improve task outputs.](slides/module-2/02.webp)](slides/agentic_workflows_M2_learner.pdf#page=2)  
*Slide 2 of 27 · Reflection to improve task outputs*

[![Module 2, slide 3 of 27. Revising Andrew’s dinner invitation to Tommy.](slides/module-2/03.webp)](slides/agentic_workflows_M2_learner.pdf#page=3)  
*Slide 3 of 27 · Revising Andrew’s dinner invitation to Tommy*

[![Module 2, slide 4 of 27. Reviewing a first attempt with the same or a different model.](slides/module-2/04.webp)](slides/agentic_workflows_M2_learner.pdf#page=4)  
*Slide 4 of 27 · Reviewing a first attempt with the same or a different model*

[![Module 2, slide 5 of 27. Using execution results to guide a second attempt.](slides/module-2/05.webp)](slides/agentic_workflows_M2_learner.pdf#page=5)  
*Slide 5 of 27 · Using execution results to guide a second attempt*

</details>

### 2.2 When direct generation is enough

A direct request produces an answer in one pass. Consider asking for dates in month/day/year format. **Zero-shot** supplies no worked example, **one-shot** shows one conversion, and **few-shot** provides several, such as conversions of two differently written dates. These terms describe what goes into the prompt. Reflection describes what happens after an initial answer exists.

Generating domain names and judging how easily someone could pronounce each one are different jobs. Ask the reviewer to shortlist names that are easy to say and carry no unintended meaning in other languages. For a tea-brewing guide, ask whether a reader can follow the steps or whether one is missing. An email review checks tone, facts, dates, and promises. The Self-Refine study shown in the lecture found gains across several tasks, including dialogue and math reasoning. Compare revisions on examples of your own task before choosing the extra pass. [Video 2.2 · Why not just direct generation?][v2-2] · [PDF pages 6–12](slides/agentic_workflows_M2_learner.pdf#page=6)

<details>
<summary>View original slides 6–12</summary>

[![Module 2, slide 6 of 27. Why use reflection after direct generation?.](slides/module-2/06.webp)](slides/agentic_workflows_M2_learner.pdf#page=6)  
*Slide 6 of 27 · Why use reflection after direct generation?*

[![Module 2, slide 7 of 27. Directly generating an essay or a calculation routine.](slides/module-2/07.webp)](slides/agentic_workflows_M2_learner.pdf#page=7)  
*Slide 7 of 27 · Directly generating an essay or a calculation routine*

[![Module 2, slide 8 of 27. Date-formatting prompts with zero, one, and two examples.](slides/module-2/08.webp)](slides/agentic_workflows_M2_learner.pdf#page=8)  
*Slide 8 of 27 · Date-formatting prompts with zero, one, and two examples*

[![Module 2, slide 9 of 27. Two direct-generation examples with zero-shot prompts.](slides/module-2/09.webp)](slides/agentic_workflows_M2_learner.pdf#page=9)  
*Slide 9 of 27 · Two direct-generation examples with zero-shot prompts*

[![Module 2, slide 10 of 27. Performance across seven tasks in the Self-Refine comparison.](slides/module-2/10.webp)](slides/agentic_workflows_M2_learner.pdf#page=10)  
*Slide 10 of 27 · Performance across seven tasks in the Self-Refine comparison*

[![Module 2, slide 11 of 27. Review criteria for a table, tea instructions, and domain names.](slides/module-2/11.webp)](slides/agentic_workflows_M2_learner.pdf#page=11)  
*Slide 11 of 27 · Review criteria for a table, tea instructions, and domain names*

[![Module 2, slide 12 of 27. Targeted checks for domain names and email.](slides/module-2/12.webp)](slides/agentic_workflows_M2_learner.pdf#page=12)  
*Slide 12 of 27 · Targeted checks for domain names and email*

</details>

### 2.3 Reviewing the chart the reader sees

The chart task compares first-quarter coffee sales in 2024 and 2025. The first chart already had one bar for each year. Each bar stacked the drink types, so it showed the total for each quarter well, but made it hard to compare the same drink across years. The revision kept the two year groups and gave each drink its own bar starting at zero.

A **multimodal** reviewer can inspect images as well as text. It received the rendered chart, the instructions that generated it, and the conversation so far. Acting as a data analyst, it checked readability, clarity, and completeness, and revised the instructions. Running that revision produced the second chart. Try comparing latte sales between the two years. In the second chart you can compare heights directly. [Video 2.3 · Chart generation workflow][v2-3] · [PDF pages 13–16](slides/agentic_workflows_M2_learner.pdf#page=13)

<details>
<summary>View original slides 13–16</summary>

[![Module 2, slide 13 of 27. Chart generation workflow.](slides/module-2/13.webp)](slides/agentic_workflows_M2_learner.pdf#page=13)  
*Slide 13 of 27 · Chart generation workflow*

[![Module 2, slide 14 of 27. Coffee sales data and the first-quarter comparison.](slides/module-2/14.webp)](slides/agentic_workflows_M2_learner.pdf#page=14)  
*Slide 14 of 27 · Coffee sales data and the first-quarter comparison*

[![Module 2, slide 15 of 27. Stacked and grouped bars for coffee sales in 2024 and 2025.](slides/module-2/15.webp)](slides/agentic_workflows_M2_learner.pdf#page=15)  
*Slide 15 of 27 · Stacked and grouped bars for coffee sales in 2024 and 2025*

[![Module 2, slide 16 of 27. A second model reviews the chart image and revises it.](slides/module-2/16.webp)](slides/agentic_workflows_M2_learner.pdf#page=16)  
*Slide 16 of 27 · A second model reviews the chart image and revises it*

</details>

### 2.4 Measuring the benefit of reflection

Compare the original and revised approaches on the **same requests**. For database questions, write down the expected answers and check what each query returns. The example asks how many items sold in May 2025. The verified count is 1,201. The first query returned 980 and the revised one returned 1,201. Across the example evaluation set, accuracy rose from 87% to 95%. Rerun the set when the review instructions change.

For charts, several designs may be equally defensible. Simply asking an **LLM judge** to choose between two pictures can introduce **position bias**. The judge may favor whichever picture appears first. Give each chart the same **rubric**, a set of explicit checks. Does it have a clear title, labeled axes, an appropriate chart type, and sensible axis ranges? Score each applicable criterion zero or one and compare the totals. You can inspect the individual decisions as well as the score. [Video 2.4 · Evaluating the impact of reflection][v2-4] · [PDF pages 17–22](slides/agentic_workflows_M2_learner.pdf#page=17)

<details>
<summary>View original slides 17–22</summary>

[![Module 2, slide 17 of 27. Evaluating the impact of reflection.](slides/module-2/17.webp)](slides/agentic_workflows_M2_learner.pdf#page=17)  
*Slide 17 of 27 · Evaluating the impact of reflection*

[![Module 2, slide 18 of 27. Database answers and accuracy before and after reflection.](slides/module-2/18.webp)](slides/agentic_workflows_M2_learner.pdf#page=18)  
*Slide 18 of 27 · Database answers and accuracy before and after reflection*

[![Module 2, slide 19 of 27. Evaluating the quality of the two coffee charts.](slides/module-2/19.webp)](slides/agentic_workflows_M2_learner.pdf#page=19)  
*Slide 19 of 27 · Evaluating the quality of the two coffee charts*

[![Module 2, slide 20 of 27. How the order of two images can influence a judge.](slides/module-2/20.webp)](slides/agentic_workflows_M2_learner.pdf#page=20)  
*Slide 20 of 27 · How the order of two images can influence a judge*

[![Module 2, slide 21 of 27. Scoring charts with yes-or-no rubric items.](slides/module-2/21.webp)](slides/agentic_workflows_M2_learner.pdf#page=21)  
*Slide 21 of 27 · Scoring charts with yes-or-no rubric items*

[![Module 2, slide 22 of 27. Objective and subjective evaluations of reflection.](slides/module-2/22.webp)](slides/agentic_workflows_M2_learner.pdf#page=22)  
*Slide 22 of 27 · Objective and subjective evaluations of reflection*

</details>

### 2.5 Bringing outside evidence into the review

A reviewer can miss the same thing the writer missed. **External feedback** supplies a new observation. A name-matching tool can flag RivalCo in marketing copy, a word counter can tell whether an essay exceeds its limit, and a web search can help check a draft’s claim about when the Taj Mahal was built. A runtime can report what happened when it tried to execute a proposed solution.

The choice of feedback matters. A query can run successfully and still return the wrong month’s sales. The execution result helps diagnose one kind of failure. A known answer or a check on the selected dates helps diagnose the other. When further prompt edits stop helping, look for an observation that would let a reviewer catch the remaining error. [Video 2.5 · Using external feedback][v2-5] · [PDF pages 23–26](slides/agentic_workflows_M2_learner.pdf#page=23)

<details>
<summary>View original slides 23–27</summary>

[![Module 2, slide 23 of 27. Using external feedback.](slides/module-2/23.webp)](slides/agentic_workflows_M2_learner.pdf#page=23)  
*Slide 23 of 27 · Using external feedback*

[![Module 2, slide 24 of 27. Prompting, reflection, and external feedback compared.](slides/module-2/24.webp)](slides/agentic_workflows_M2_learner.pdf#page=24)  
*Slide 24 of 27 · Prompting, reflection, and external feedback compared*

[![Module 2, slide 25 of 27. An execution error informs the next revision.](slides/module-2/25.webp)](slides/agentic_workflows_M2_learner.pdf#page=25)  
*Slide 25 of 27 · An execution error informs the next revision*

[![Module 2, slide 26 of 27. Outside checks for competitor names, factual claims, and word limits.](slides/module-2/26.webp)](slides/agentic_workflows_M2_learner.pdf#page=26)  
*Slide 26 of 27 · Outside checks for competitor names, factual claims, and word limits*

[![Module 2, slide 27 of 27. End of Module 2.](slides/module-2/27.webp)](slides/agentic_workflows_M2_learner.pdf#page=27)  
*Slide 27 of 27 · End of Module 2*

</details>

> **Self-check.** A judge prefers the first coffee chart. You swap the pictures and it still prefers the first. What does that tell you? Its choice changes with presentation order. Score each chart independently against the same criteria, then inspect the items responsible for any difference.

**Practice and assessment.** The chart lab applies visual critique to a first draft. The SQL lab uses reflection on questions answered from a database. SQL is the language used to request data from relational databases. The graded writing lab develops a draft, critique, and revision cycle for an essay, the first stage of the research agent. The module also includes a quiz. [Module 2 transcript][t2]

## Module 3. Tool use

A model can explain how time zones work. To answer “What time is it in Auckland right now?” it needs a clock. Tool use connects the language part of a request to a source of facts or a service that can carry out an action.

[![Module 3, slide 1 of 24. Tool Use.](slides/module-3/01.webp)](slides/agentic_workflows_M3_learner.pdf#page=1)

Original slides by Andrew Ng for DeepLearning.AI. [Open Module 3 PDF (24 slides)](slides/agentic_workflows_M3_learner.pdf) · [Source and license](#sources)

### 3.1 What a tool adds

A **tool** is an operation the application makes available to the model. It can retrieve information, perform a calculation, or change something outside the conversation. A current-time question calls for a clock. The lecture’s general question about caffeine in green tea needs no clock. The examples also use web search to find Italian restaurants near Mountain View, a database query to identify buyers of white sunglasses, and a calculator to work out ten years of compound interest.

Many tools use a service’s **application programming interface (API)**, the operations it offers to other software. To arrange a Thursday meeting with Alice, the assistant checks the calendar, chooses the open 3 p.m. slot, creates the appointment, then reports the confirmation. The developer selects the available tools. Within that set, the model can decide which tool fits the request and whether it needs another result before answering. [Video 3.1 · What are tools?][v3-1] · [PDF pages 2–6](slides/agentic_workflows_M3_learner.pdf#page=2)

<details>
<summary>View original slides 2–6</summary>

[![Module 3, slide 2 of 24. What are tools?.](slides/module-3/02.webp)](slides/agentic_workflows_M3_learner.pdf#page=2)  
*Slide 2 of 24 · What are tools?*

[![Module 3, slide 3 of 24. A clock gives the model access to the current time.](slides/module-3/03.webp)](slides/agentic_workflows_M3_learner.pdf#page=3)  
*Slide 3 of 24 · A clock gives the model access to the current time*

[![Module 3, slide 4 of 24. Choosing when to use the clock.](slides/module-3/04.webp)](slides/agentic_workflows_M3_learner.pdf#page=4)  
*Slide 4 of 24 · Choosing when to use the clock*

[![Module 3, slide 5 of 24. Restaurant search, sunglasses customers, and compound interest.](slides/module-3/05.webp)](slides/agentic_workflows_M3_learner.pdf#page=5)  
*Slide 5 of 24 · Restaurant search, sunglasses customers, and compound interest*

[![Module 3, slide 6 of 24. Checking a calendar and booking Alice’s appointment.](slides/module-3/06.webp)](slides/agentic_workflows_M3_learner.pdf#page=6)  
*Slide 6 of 24 · Checking a calendar and booking Alice’s appointment*

</details>

### 3.2 From a model request to a real result

The first clock takes no input and returns a local time. When the user asks for the time in New Zealand, the second clock needs a time zone. The model requests the tool and supplies the Pacific/Auckland zone. The application recognizes the request, calls the clock, and puts the time it received back into the conversation. The model can then express that observation in ordinary language.

**Arguments** are the inputs to a tool, such as the time zone. The **result** is what the tool actually returned. Keeping the request and result separate makes a failed lookup visible. A message asking a calendar service to create an event is evidence of an attempt. The service’s response tells you whether it succeeded. [Video 3.2 · Creating a tool][v3-2] · [PDF pages 7–10](slides/agentic_workflows_M3_learner.pdf#page=7)

<details>
<summary>View original slides 7–10</summary>

[![Module 3, slide 7 of 24. Creating a tool.](slides/module-3/07.webp)](slides/agentic_workflows_M3_learner.pdf#page=7)  
*Slide 7 of 24 · Creating a tool*

[![Module 3, slide 8 of 24. An operation the model can ask the application to run.](slides/module-3/08.webp)](slides/agentic_workflows_M3_learner.pdf#page=8)  
*Slide 8 of 24 · An operation the model can ask the application to run*

[![Module 3, slide 9 of 24. Returning a clock result to the model.](slides/module-3/09.webp)](slides/agentic_workflows_M3_learner.pdf#page=9)  
*Slide 9 of 24 · Returning a clock result to the model*

[![Module 3, slide 10 of 24. A clock request with the Pacific/Auckland time zone.](slides/module-3/10.webp)](slides/agentic_workflows_M3_learner.pdf#page=10)  
*Slide 10 of 24 · A clock request with the Pacific/Auckland time zone*

</details>

### 3.3 Describing tools so the model can use them

A **schema** is a structured description of an operation. The tool name identifies it, a description explains what it does, and its parameters say which inputs it accepts. The first clock has no parameters. The second expects a time-zone name from the IANA database, such as Pacific/Auckland. A model that understands the user’s question can still make an unusable call if the expected format is ambiguous.

The lecture uses the aisuite library to turn function documentation into a JSON Schema description and manage repeated requests for tools. Its example limits the exchange to five turns. Whether the application manages the steps itself or a library handles them, each returned observation must reach the model before it can inform the answer. [Video 3.3 · Tool syntax][v3-3] · [PDF pages 11–14](slides/agentic_workflows_M3_learner.pdf#page=11)

<details>
<summary>View original slides 11–14</summary>

[![Module 3, slide 11 of 24. Tool syntax.](slides/module-3/11.webp)](slides/agentic_workflows_M3_learner.pdf#page=11)  
*Slide 11 of 24 · Tool syntax*

[![Module 3, slide 12 of 24. Describing a clock for the model and bounding the number of turns.](slides/module-3/12.webp)](slides/agentic_workflows_M3_learner.pdf#page=12)  
*Slide 12 of 24 · Describing a clock for the model and bounding the number of turns*

[![Module 3, slide 13 of 24. A tool name and description in its schema.](slides/module-3/13.webp)](slides/agentic_workflows_M3_learner.pdf#page=13)  
*Slide 13 of 24 · A tool name and description in its schema*

[![Module 3, slide 14 of 24. Describing the clock’s time-zone parameter.](slides/module-3/14.webp)](slides/agentic_workflows_M3_learner.pdf#page=14)  
*Slide 14 of 24 · Describing the clock’s time-zone parameter*

</details>

### 3.4 Code execution as a general-purpose tool

A calculator with one operation per button illustrates a design limit. It can add 13.2 and 18.9 and return 32.1, but what happens when someone asks for the square root of two? An execution tool gives the model a more flexible option. It can express the computation, ask a separate runtime to carry it out, and use the result, about 1.4142, in its answer. If execution produces an error, the reviewer can use the error message to revise the first attempt.

That flexibility changes what the application is allowing. A narrow calculator only performs its advertised calculation. A general runtime can potentially reach files or other services. The lecture introduces a **sandbox**, an isolated environment that restricts what the generated computation can access. The design should match the access needed for the task. [Video 3.4 · Code execution][v3-4] · [PDF pages 15–19](slides/agentic_workflows_M3_learner.pdf#page=15)

<details>
<summary>View original slides 15–19</summary>

[![Module 3, slide 15 of 24. Code execution.](slides/module-3/15.webp)](slides/agentic_workflows_M3_learner.pdf#page=15)  
*Slide 15 of 24 · Code execution*

[![Module 3, slide 16 of 24. The limits of a calculator with four operations.](slides/module-3/16.webp)](slides/agentic_workflows_M3_learner.pdf#page=16)  
*Slide 16 of 24 · The limits of a calculator with four operations*

[![Module 3, slide 17 of 24. Using an execution tool to find the square root of two.](slides/module-3/17.webp)](slides/agentic_workflows_M3_learner.pdf#page=17)  
*Slide 17 of 24 · Using an execution tool to find the square root of two*

[![Module 3, slide 18 of 24. Revising a draft after observing an execution error.](slides/module-3/18.webp)](slides/agentic_workflows_M3_learner.pdf#page=18)  
*Slide 18 of 24 · Revising a draft after observing an execution error*

[![Module 3, slide 19 of 24. Isolating an execution environment.](slides/module-3/19.webp)](slides/agentic_workflows_M3_learner.pdf#page=19)  
*Slide 19 of 24 · Isolating an execution environment*

</details>

### 3.5 Model Context Protocol (MCP)

**MCP** gives applications and external services a common way to describe and access capabilities. An AI application acts as a **host**. Its **client** connects to a **server**, which can offer tools or expose resources such as documents. An application can discover which tools a connected server offers and what inputs each expects. This helps developers reuse a service’s integration across assistants.

The slide illustrates the integration effort with three apps and four services, including Slack, Google Drive, GitHub, and PostgreSQL. Connecting every pair separately would take 12 integrations. With a shared protocol, each app implements the client side and each service the server side, giving seven pieces in this simplified example. A prebuilt client such as Claude Desktop can then use a GitHub server to ask about pull requests, proposed changes to a repository. What it can retrieve depends on what the server exposes and the connection permits. [Video 3.5 · MCP][v3-5] · [PDF pages 20–23](slides/agentic_workflows_M3_learner.pdf#page=20) · [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture)

<details>
<summary>View original slides 20–24</summary>

[![Module 3, slide 20 of 24. Model Context Protocol.](slides/module-3/20.webp)](slides/agentic_workflows_M3_learner.pdf#page=20)  
*Slide 20 of 24 · Model Context Protocol*

[![Module 3, slide 21 of 24. Connecting several apps to shared services.](slides/module-3/21.webp)](slides/agentic_workflows_M3_learner.pdf#page=21)  
*Slide 21 of 24 · Connecting several apps to shared services*

[![Module 3, slide 22 of 24. Examples of existing MCP clients and servers.](slides/module-3/22.webp)](slides/agentic_workflows_M3_learner.pdf#page=22)  
*Slide 22 of 24 · Examples of existing MCP clients and servers*

[![Module 3, slide 23 of 24. Claude’s interface with the search and tools control.](slides/module-3/23.webp)](slides/agentic_workflows_M3_learner.pdf#page=23)  
*Slide 23 of 24 · Claude’s interface with the search and tools control*

[![Module 3, slide 24 of 24. End of Module 3.](slides/module-3/24.webp)](slides/agentic_workflows_M3_learner.pdf#page=24)  
*Slide 24 of 24 · End of Module 3*

</details>

> **Self-check.** For Alice’s Thursday meeting, is finding an open slot enough to tell her the appointment is booked? The availability result only identifies a possible time. The calendar service must also confirm that it created the event. Those two tool results support different claims.

**Practice and assessment.** One lab turns ordinary functions into model-facing tools. The email-assistant lab combines tools to handle a mailbox request. The graded research lab adds web and academic-paper search to the writing workflow, then reviews and formats the report. The module quiz covers tool use. [Module 3 transcript][t3]

## Module 4. Practical tips for building agentic AI

Suppose a research report omits the most important paper on its topic. Making the writer more eloquent might hide the problem. Inspecting the search terms, retrieved sources, and final draft can reveal where the evidence disappeared. This module teaches how to turn that observation into a test and use it to choose the next improvement.

[![Module 4, slide 1 of 40. Practical Tips for Building Agentic AI.](slides/module-4/01.webp)](slides/agentic_workflows_M4_learner.pdf#page=1)

Original slides by Andrew Ng for DeepLearning.AI. [Open Module 4 PDF (40 slides)](slides/agentic_workflows_M4_learner.pdf) · [Source and license](#sources)

### 4.1 Designing evaluations

Start with a working version and inspect a small set of realistic cases. Ng suggests roughly 10–20 examples for a first pass. If an invoice reader confuses the issue date with the due date, label the due dates by hand, request one consistent date format, and measure how often the extracted value matches. For the slide’s invoice, August 20, 2025 becomes 2025/08/20. Rerun those cases after changing the workflow.

Two questions determine the kind of eval you need. Can a fixed rule judge the result, or does it require interpretation? Does each input need its own reference answer, sometimes called **ground truth**?

| How the output is scored | A reference for each case | One standard across cases |
| --- | --- | --- |
| A fixed rule | Compare the extracted due date with the verified date on that invoice. | Count the words in each Instagram caption and check the shared ten-word limit. |
| A model using criteria | Choose three to five talking points for each report. Ask the judge to count the talking points it finds and name them. For black holes, examples include the event horizon and radio telescopes. | Score every chart with the same visual-clarity rubric, including whether its axes are labeled. |

Check that the metric agrees with informed human judgment. A length check can catch an overlong caption while saying nothing about how persuasive it is. [Video 4.1 · Evaluations (evals)][v4-1] · [PDF pages 2–11](slides/agentic_workflows_M4_learner.pdf#page=2)

<details>
<summary>View original slides 2–11</summary>

[![Module 4, slide 2 of 40. Evaluations.](slides/module-4/02.webp)](slides/agentic_workflows_M4_learner.pdf#page=2)  
*Slide 2 of 40 · Evaluations*

[![Module 4, slide 3 of 40. Spotting incorrect due dates in an invoice workflow.](slides/module-4/03.webp)](slides/agentic_workflows_M4_learner.pdf#page=3)  
*Slide 3 of 40 · Spotting incorrect due dates in an invoice workflow*

[![Module 4, slide 4 of 40. Comparing extracted dates with manually verified dates.](slides/module-4/04.webp)](slides/agentic_workflows_M4_learner.pdf#page=4)  
*Slide 4 of 40 · Comparing extracted dates with manually verified dates*

[![Module 4, slide 5 of 40. Using a small evaluation set to guide changes.](slides/module-4/05.webp)](slides/agentic_workflows_M4_learner.pdf#page=5)  
*Slide 5 of 40 · Using a small evaluation set to guide changes*

[![Module 4, slide 6 of 40. Marketing captions with a ten-word limit.](slides/module-4/06.webp)](slides/agentic_workflows_M4_learner.pdf#page=6)  
*Slide 6 of 40 · Marketing captions with a ten-word limit*

[![Module 4, slide 7 of 40. Checking the length of generated captions.](slides/module-4/07.webp)](slides/agentic_workflows_M4_learner.pdf#page=7)  
*Slide 7 of 40 · Checking the length of generated captions*

[![Module 4, slide 8 of 40. Research reports that miss important findings.](slides/module-4/08.webp)](slides/agentic_workflows_M4_learner.pdf#page=8)  
*Slide 8 of 40 · Research reports that miss important findings*

[![Module 4, slide 9 of 40. Assessing essays against expert talking points.](slides/module-4/09.webp)](slides/agentic_workflows_M4_learner.pdf#page=9)  
*Slide 9 of 40 · Assessing essays against expert talking points*

[![Module 4, slide 10 of 40. Two dimensions for choosing an evaluation.](slides/module-4/10.webp)](slides/agentic_workflows_M4_learner.pdf#page=10)  
*Slide 10 of 40 · Two dimensions for choosing an evaluation*

[![Module 4, slide 11 of 40. Starting small and improving the metric.](slides/module-4/11.webp)](slides/agentic_workflows_M4_learner.pdf#page=11)  
*Slide 11 of 40 · Starting small and improving the metric*

</details>

### 4.2 Finding the step worth fixing

Collect runs with unsatisfactory final answers and inspect their traces. In the research agent, read the search terms, the results the search service returned, the sources selected, and the report. One recorded step within a trace is often called a **span**. Compare each step with what a competent person could have produced **from the same input**. A source selector can choose only among the candidates it receives.

Make a tally with one row per failed run and a column for each suspected cause. The black-hole search yielded too many blogs and too few research papers. For fruit-harvesting robotics, broad terms led to material aimed at elementary-school students. In the slide’s illustrative tally, 5% of cases had a search-term problem, 45% a search-results problem, and 10% a problem selecting the best five sources. These columns point first to the search service and its settings. [Video 4.2 · Error analysis and prioritizing next steps][v4-2] · [PDF pages 12–17](slides/agentic_workflows_M4_learner.pdf#page=12)

<details>
<summary>View original slides 12–17</summary>

[![Module 4, slide 12 of 40. Error analysis and prioritizing next steps.](slides/module-4/12.webp)](slides/agentic_workflows_M4_learner.pdf#page=12)  
*Slide 12 of 40 · Error analysis and prioritizing next steps*

[![Module 4, slide 13 of 40. Missing key points in a research report.](slides/module-4/13.webp)](slides/agentic_workflows_M4_learner.pdf#page=13)  
*Slide 13 of 40 · Missing key points in a research report*

[![Module 4, slide 14 of 40. Possible causes of a weak report at each stage.](slides/module-4/14.webp)](slides/agentic_workflows_M4_learner.pdf#page=14)  
*Slide 14 of 40 · Possible causes of a weak report at each stage*

[![Module 4, slide 15 of 40. A trace of the black-hole research workflow.](slides/module-4/15.webp)](slides/agentic_workflows_M4_learner.pdf#page=15)  
*Slide 15 of 40 · A trace of the black-hole research workflow*

[![Module 4, slide 16 of 40. Counting issues with queries, results, and source selection.](slides/module-4/16.webp)](slides/agentic_workflows_M4_learner.pdf#page=16)  
*Slide 16 of 40 · Counting issues with queries, results, and source selection*

[![Module 4, slide 17 of 40. Using trace evidence to prioritize improvements.](slides/module-4/17.webp)](slides/agentic_workflows_M4_learner.pdf#page=17)  
*Slide 17 of 40 · Using trace evidence to prioritize improvements*

</details>

### 4.3 Applying error analysis to invoices and email

For an incorrect invoice date, inspect the converted document first. If the due date disappeared during conversion, improve document reading. If both dates survived and the model chose the issue date, work on field extraction. In the slide’s sample of incorrect due dates, 15% involved PDF-to-text errors and 87% involved model extraction errors. A single invoice could have both.

Trace a bad customer email in the same way. In that example, 75% of the reviewed failures involved the model’s database query, 4% involved the database result, and 30% involved the drafted email. Querying the wrong table, retrieving an inaccurate record, and writing a defensive reply call for different fixes. The categories overlap, and the denominator is the set of failed emails under review. [Video 4.3 · More error analysis examples][v4-3] · [PDF pages 18–22](slides/agentic_workflows_M4_learner.pdf#page=18)

<details>
<summary>View original slides 18–22</summary>

[![Module 4, slide 18 of 40. More error analysis examples.](slides/module-4/18.webp)](slides/agentic_workflows_M4_learner.pdf#page=18)  
*Slide 18 of 40 · More error analysis examples*

[![Module 4, slide 19 of 40. Following an invoice from PDF to database.](slides/module-4/19.webp)](slides/agentic_workflows_M4_learner.pdf#page=19)  
*Slide 19 of 40 · Following an invoice from PDF to database*

[![Module 4, slide 20 of 40. PDF conversion and field extraction errors in failed invoices.](slides/module-4/20.webp)](slides/agentic_workflows_M4_learner.pdf#page=20)  
*Slide 20 of 40 · PDF conversion and field extraction errors in failed invoices*

[![Module 4, slide 21 of 40. The workflow for Susan’s wrong-item email.](slides/module-4/21.webp)](slides/agentic_workflows_M4_learner.pdf#page=21)  
*Slide 21 of 40 · The workflow for Susan’s wrong-item email*

[![Module 4, slide 22 of 40. Query, database, and drafting errors in failed emails.](slides/module-4/22.webp)](slides/agentic_workflows_M4_learner.pdf#page=22)  
*Slide 22 of 40 · Query, database, and drafting errors in failed emails*

</details>

### 4.4 Testing one component at a time

If search is the problem, try a test that ends when search returns. For several questions, make a reference list of useful web resources. Track overlap while varying the search engine, number of results, or date range. The slide suggests the **F1 score**, which combines precision and recall. For a small worked example, suppose four pages are returned, three of which appear on a five-page reference list. **Precision** is 3 out of 4 returned pages. **Recall** is 3 out of 5 reference pages. A search that returns one excellent page still misses most of the useful sources.

This shorter test makes small differences easier to see because drafting and editing cannot introduce variation. Once search improves, rerun the complete workflow. A better source list only helps the reader if the report actually uses it. [Video 4.4 · Component-level evaluations][v4-4] · [PDF pages 23–26](slides/agentic_workflows_M4_learner.pdf#page=23)

<details>
<summary>View original slides 23–26</summary>

[![Module 4, slide 23 of 40. Component-level evaluations.](slides/module-4/23.webp)](slides/agentic_workflows_M4_learner.pdf#page=23)  
*Slide 23 of 40 · Component-level evaluations*

[![Module 4, slide 24 of 40. The cost of evaluating the complete research workflow.](slides/module-4/24.webp)](slides/agentic_workflows_M4_learner.pdf#page=24)  
*Slide 24 of 40 · The cost of evaluating the complete research workflow*

[![Module 4, slide 25 of 40. Measuring the search tool against a list of useful resources.](slides/module-4/25.webp)](slides/agentic_workflows_M4_learner.pdf#page=25)  
*Slide 25 of 40 · Measuring the search tool against a list of useful resources*

[![Module 4, slide 26 of 40. Benefits of testing an individual component.](slides/module-4/26.webp)](slides/agentic_workflows_M4_learner.pdf#page=26)  
*Slide 26 of 40 · Benefits of testing an individual component*

</details>

### 4.5 Matching a fix to the failure

For a retrieval problem, try changing the search date range, number of results, or search provider. In **retrieval-augmented generation (RAG)**, the system retrieves passages for the model to use when composing an answer. Passage size controls the amount of context. The similarity threshold controls which passages qualify as matches. A detection model has a comparable setting for how much evidence it requires before reporting a detection. Judge candidate changes on the same cases.

For a language-model step, clarify the instruction, give a worked example, try another model, split the task, or fine-tune on relevant data. The slide asks two models to identify personal details in a support record, list them by type, and mask them in the text using a specified format. In that example, Llama 3.1 8B missed details and formatting instructions, while GPT-5 met both checks. A small collection of your own test cases helps you choose a model for the particular job. [Video 4.5 · How to address problems you identify][v4-5] · [PDF pages 27–33](slides/agentic_workflows_M4_learner.pdf#page=27)

<details>
<summary>View original slides 27–33</summary>

[![Module 4, slide 27 of 40. How to address problems you identify.](slides/module-4/27.webp)](slides/agentic_workflows_M4_learner.pdf#page=27)  
*Slide 27 of 40 · How to address problems you identify*

[![Module 4, slide 28 of 40. Tuning or replacing retrieval and other non-LLM components.](slides/module-4/28.webp)](slides/agentic_workflows_M4_learner.pdf#page=28)  
*Slide 28 of 40 · Tuning or replacing retrieval and other non-LLM components*

[![Module 4, slide 29 of 40. Improving a language-model step.](slides/module-4/29.webp)](slides/agentic_workflows_M4_learner.pdf#page=29)  
*Slide 29 of 40 · Improving a language-model step*

[![Module 4, slide 30 of 40. Instructions for finding, classifying, and masking personal details.](slides/module-4/30.webp)](slides/agentic_workflows_M4_learner.pdf#page=30)  
*Slide 30 of 40 · Instructions for finding, classifying, and masking personal details*

[![Module 4, slide 31 of 40. The Llama 3.1 8B instruction-following example.](slides/module-4/31.webp)](slides/agentic_workflows_M4_learner.pdf#page=31)  
*Slide 31 of 40 · The Llama 3.1 8B instruction-following example*

[![Module 4, slide 32 of 40. The GPT-5 instruction-following example.](slides/module-4/32.webp)](slides/agentic_workflows_M4_learner.pdf#page=32)  
*Slide 32 of 40 · The GPT-5 instruction-following example*

[![Module 4, slide 33 of 40. Building experience with different models.](slides/module-4/33.webp)](slides/agentic_workflows_M4_learner.pdf#page=33)  
*Slide 33 of 40 · Building experience with different models*

</details>

### 4.6 Reducing waiting time and cost

**Latency** is how long the user waits. The research-agent example takes 7 seconds to prepare the search, 5 to run it, 3 to select sources, 11 to fetch, and 18 to draft. That is 44 seconds in sequence. Drafting is the longest individual step, while independent downloads are candidates to run together.

Track cost separately. Model charges often depend on text units called **tokens**. Tools can charge per request, and running your own software consumes computing capacity. The slide’s illustrative prices include $0.03 for PDF-to-text, $0.016 for search, and $0.009 in model charges for drafting. Here, the longest step and the most expensive operation are different. A faster or smaller model may be adequate for an early step. Rerun quality checks after the change. [Video 4.6 · Latency, cost optimization][v4-6] · [PDF pages 34–37](slides/agentic_workflows_M4_learner.pdf#page=34)

<details>
<summary>View original slides 34–37</summary>

[![Module 4, slide 34 of 40. Latency and cost optimization.](slides/module-4/34.webp)](slides/agentic_workflows_M4_learner.pdf#page=34)  
*Slide 34 of 40 · Latency and cost optimization*

[![Module 4, slide 35 of 40. Time spent in each stage of the research workflow.](slides/module-4/35.webp)](slides/agentic_workflows_M4_learner.pdf#page=35)  
*Slide 35 of 40 · Time spent in each stage of the research workflow*

[![Module 4, slide 36 of 40. Token, API, and compute charges.](slides/module-4/36.webp)](slides/agentic_workflows_M4_learner.pdf#page=36)  
*Slide 36 of 40 · Token, API, and compute charges*

[![Module 4, slide 37 of 40. Illustrative costs for each research-agent operation.](slides/module-4/37.webp)](slides/agentic_workflows_M4_learner.pdf#page=37)  
*Slide 37 of 40 · Illustrative costs for each research-agent operation*

</details>

### 4.7 A development process you can repeat

Build a first version that completes the task. Read its outputs and traces, turn recurring problems into end-to-end checks, and use error analysis to decide which component needs its own test. Move between these activities as the system matures. Early on, reading a handful of traces may teach you more than adding instrumentation everywhere.

For the missing-paper example, record the omission, test whether search can retrieve the paper, and then check whether the revised report uses it appropriately. That last check reconnects the engineering change to the outcome the reader needed. [Video 4.7 · Development process summary][v4-7] · [PDF pages 38–39](slides/agentic_workflows_M4_learner.pdf#page=38)

<details>
<summary>View original slides 38–40</summary>

[![Module 4, slide 38 of 40. Development process summary.](slides/module-4/38.webp)](slides/agentic_workflows_M4_learner.pdf#page=38)  
*Slide 38 of 40 · Development process summary*

[![Module 4, slide 39 of 40. Building, examining outputs, evaluating, and improving components.](slides/module-4/39.webp)](slides/agentic_workflows_M4_learner.pdf#page=39)  
*Slide 39 of 40 · Building, examining outputs, evaluating, and improving components*

[![Module 4, slide 40 of 40. End of Module 4.](slides/module-4/40.webp)](slides/agentic_workflows_M4_learner.pdf#page=40)  
*Slide 40 of 40 · End of Module 4*

</details>

> **Self-check.** In the email analysis, 75% of the reviewed failures involved the model’s query. Can you conclude that three quarters of all customer emails get a bad query? The tally started with unsuccessful replies. To estimate the overall rate, you would also need the cases where the workflow succeeded.

**Practice and assessment.** The research-workflow lab isolates the search step and measures the share of returned sources that come from preferred domains. A result from a trusted domain can still be irrelevant to the question, so inspect examples alongside the score. The module also includes a quiz. [Module 4 transcript][t4]

## Module 5. Patterns for highly autonomous agents

Some requests arrive in too many forms for a developer to prescribe every step. Planning lets the model propose a route once it sees the request. Multi-agent collaboration gives parts of the work to specialists. These are separate choices. A team can follow a fixed sequence, and one agent can make a plan on its own.

[![Module 5, slide 1 of 30. Patterns for Highly Autonomous Agents.](slides/module-5/01.webp)](slides/agentic_workflows_M5_learner.pdf#page=1)

Original slides by Andrew Ng for DeepLearning.AI. [Open Module 5 PDF (30 slides)](slides/agentic_workflows_M5_learner.pdf) · [Source and license](#sources)

### 5.1 Planning a workflow

A shopper wants round sunglasses that are in stock and cost less than $100. To answer, a retail assistant needs product descriptions, inventory, and prices. The planner receives the goal and the available operations. It narrows the catalogue by shape, checks stock, then checks price. The round Moon model costs $120 and exceeds the budget. The Classic costs $60 and has nine in stock, so it meets all three conditions.

After planning, each step receives the information it needs from earlier steps. For a return, the agent checks the shopper’s past purchases, identifies the gold-framed pair, and processes the return for that item. The email example uses a different sequence. It finds Bob’s New York dinner invitation, replies to confirm attendance, then archives the original message. In both cases the later action depends on identifying the right item first. [Video 5.1 · Planning workflows][v5-1] · [PDF pages 2–6](slides/agentic_workflows_M5_learner.pdf#page=2)

<details>
<summary>View original slides 2–6</summary>

[![Module 5, slide 2 of 30. Planning workflows.](slides/module-5/02.webp)](slides/agentic_workflows_M5_learner.pdf#page=2)  
*Slide 2 of 30 · Planning workflows*

[![Module 5, slide 3 of 30. Round sunglasses in stock for less than $100.](slides/module-5/03.webp)](slides/agentic_workflows_M5_learner.pdf#page=3)  
*Slide 3 of 30 · Round sunglasses in stock for less than $100*

[![Module 5, slide 4 of 30. Checking descriptions, inventory, and price.](slides/module-5/04.webp)](slides/agentic_workflows_M5_learner.pdf#page=4)  
*Slide 4 of 30 · Checking descriptions, inventory, and price*

[![Module 5, slide 5 of 30. Identifying and returning the gold-framed pair.](slides/module-5/05.webp)](slides/agentic_workflows_M5_learner.pdf#page=5)  
*Slide 5 of 30 · Identifying and returning the gold-framed pair*

[![Module 5, slide 6 of 30. Finding Bob’s dinner invitation, replying, and archiving it.](slides/module-5/06.webp)](slides/agentic_workflows_M5_learner.pdf#page=6)  
*Slide 6 of 30 · Finding Bob’s dinner invitation, replying, and archiving it*

</details>

### 5.2 Making a plan executable

A person can follow “check which of these are in stock.” An application needs to know which operation to perform, which sunglasses “these” refers to, and what information to pass along. The slide’s structured plan gives the step number, its purpose, the tool name, and the arguments to pass, each in a predictable place. The stock check takes the round models found in the first step as its input.

The lecture uses **JSON** and also discusses **XML**, two formats for representing structured information. An executor can read a plan in either format and carry out its steps in sequence. A list written in everyday language may leave step boundaries or inputs ambiguous. Even a correctly formatted plan can choose the wrong operation. Reviewing the proposed actions and inspecting the returned results test two different parts of the workflow. [Video 5.2 · Creating and executing LLM plans][v5-2] · [PDF pages 7–9](slides/agentic_workflows_M5_learner.pdf#page=7)

<details>
<summary>View original slides 7–9</summary>

[![Module 5, slide 7 of 30. Creating and executing model-generated plans.](slides/module-5/07.webp)](slides/agentic_workflows_M5_learner.pdf#page=7)  
*Slide 7 of 30 · Creating and executing model-generated plans*

[![Module 5, slide 8 of 30. Passing each sunglasses lookup result to the next step.](slides/module-5/08.webp)](slides/agentic_workflows_M5_learner.pdf#page=8)  
*Slide 8 of 30 · Passing each sunglasses lookup result to the next step*

[![Module 5, slide 9 of 30. Recording steps, tools, and arguments in a structured plan.](slides/module-5/09.webp)](slides/agentic_workflows_M5_learner.pdf#page=9)  
*Slide 9 of 30 · Recording steps, tools, and arguments in a structured plan*

</details>

### 5.3 Expressing a plan as a computation

The coffee-data slide asks which month had the highest hot-chocolate sales. Its proposed tool plan filters one month at a time and compares **average transaction amounts**. That answers which month had the highest average purchase value. Total sales revenue would require adding the amounts for each month. Choosing the measure is part of planning, even when every tool call works.

Adding a dedicated tool for every new question quickly gets unwieldy. With **code as action**, the model expresses several operations as one executable plan. To find the last five transaction amounts, it sorts the records by date, takes the five newest, and reads their prices. To count distinct transactions over the past seven days, it filters the dates, removes duplicate rows, and counts what remains. The lecture’s research comparison measures successful task completion using executable actions, JSON actions, and text actions. On that benchmark, the models generally completed more tasks with executable actions. [Video 5.3 · Planning with code execution][v5-3] · [PDF pages 10–15](slides/agentic_workflows_M5_learner.pdf#page=10) · [Study discussed in the lesson](https://proceedings.mlr.press/v235/wang24h.html)

<details>
<summary>View original slides 10–15</summary>

[![Module 5, slide 10 of 30. Planning with code execution.](slides/module-5/10.webp)](slides/agentic_workflows_M5_learner.pdf#page=10)  
*Slide 10 of 30 · Planning with code execution*

[![Module 5, slide 11 of 30. A month-by-month plan for hot-chocolate transactions.](slides/module-5/11.webp)](slides/agentic_workflows_M5_learner.pdf#page=11)  
*Slide 11 of 30 · A month-by-month plan for hot-chocolate transactions*

[![Module 5, slide 12 of 30. Why new transaction questions strain a fixed set of tools.](slides/module-5/12.webp)](slides/agentic_workflows_M5_learner.pdf#page=12)  
*Slide 12 of 30 · Why new transaction questions strain a fixed set of tools*

[![Module 5, slide 13 of 30. Finding the amounts of the five most recent transactions.](slides/module-5/13.webp)](slides/agentic_workflows_M5_learner.pdf#page=13)  
*Slide 13 of 30 · Finding the amounts of the five most recent transactions*

[![Module 5, slide 14 of 30. Counting distinct transactions in a seven-day window.](slides/module-5/14.webp)](slides/agentic_workflows_M5_learner.pdf#page=14)  
*Slide 14 of 30 · Counting distinct transactions in a seven-day window*

[![Module 5, slide 15 of 30. Task completion with executable, JSON, and text actions.](slides/module-5/15.webp)](slides/agentic_workflows_M5_learner.pdf#page=15)  
*Slide 15 of 30 · Task completion with executable, JSON, and text actions*

</details>

### 5.4 Dividing work among agents

A summer marketing campaign for sunglasses makes the idea concrete. A researcher uses web search to study trends and competitors. A graphic designer uses image tools for artwork and an execution tool for data visualizations. A writer turns those materials into report text and marketing copy. The writer in the diagram has no external tools of its own. Each **agent** has a role, instructions, and access to the resources that role needs. Several roles can use the same underlying model.

The useful design decision is what each role hands to the next. In the linear version, the designer receives research, and the writer receives the research, charts, and artwork. In the planned version, a marketing manager gets a description of each available agent, chooses whom to ask for each step, and reviews the final report. The same approach can assign different roles for another task. A research article, for example, might need a statistician and an editor. [Video 5.4 · Multi-agentic workflows][v5-4] · [PDF pages 16–23](slides/agentic_workflows_M5_learner.pdf#page=16)

<details>
<summary>View original slides 16–23</summary>

[![Module 5, slide 16 of 30. Multi-agentic workflows.](slides/module-5/16.webp)](slides/agentic_workflows_M5_learner.pdf#page=16)  
*Slide 16 of 30 · Multi-agentic workflows*

[![Module 5, slide 17 of 30. Specialist teams for marketing, research, and legal work.](slides/module-5/17.webp)](slides/agentic_workflows_M5_learner.pdf#page=17)  
*Slide 17 of 30 · Specialist teams for marketing, research, and legal work*

[![Module 5, slide 18 of 30. Responsibilities and tools for a three-role marketing team.](slides/module-5/18.webp)](slides/agentic_workflows_M5_learner.pdf#page=18)  
*Slide 18 of 30 · Responsibilities and tools for a three-role marketing team*

[![Module 5, slide 19 of 30. Passing sunglasses research and artwork to a writer.](slides/module-5/19.webp)](slides/agentic_workflows_M5_learner.pdf#page=19)  
*Slide 19 of 30 · Passing sunglasses research and artwork to a writer*

[![Module 5, slide 20 of 30. A planner initially described in terms of retail tools.](slides/module-5/20.webp)](slides/agentic_workflows_M5_learner.pdf#page=20)  
*Slide 20 of 30 · A planner initially described in terms of retail tools*

[![Module 5, slide 21 of 30. Describing agents as available specialists.](slides/module-5/21.webp)](slides/agentic_workflows_M5_learner.pdf#page=21)  
*Slide 21 of 30 · Describing agents as available specialists*

[![Module 5, slide 22 of 30. Giving the planner the role of marketing manager.](slides/module-5/22.webp)](slides/agentic_workflows_M5_learner.pdf#page=22)  
*Slide 22 of 30 · Giving the planner the role of marketing manager*

[![Module 5, slide 23 of 30. The manager’s plan for a summer sunglasses campaign.](slides/module-5/23.webp)](slides/agentic_workflows_M5_learner.pdf#page=23)  
*Slide 23 of 30 · The manager’s plan for a summer sunglasses campaign*

</details>

### 5.5 Choosing who communicates with whom

| Communication pattern | How work moves | What to watch for |
| --- | --- | --- |
| Linear | The researcher passes findings to the designer, who passes the findings and visuals to the writer. | Each handoff must include what the next role needs. |
| Manager and specialists | One manager assigns tasks, receives results, and decides what happens next. | The manager needs enough context to brief each specialist. |
| Deeper hierarchy | The researcher can delegate to a web researcher and a fact-checker. The writer can delegate style and citation checks. | Each extra handoff adds another place where context can be lost. |
| All-to-all | Agents can message one another directly. | The path is less predictable, and reconstructing a decision can take more work. |

Ng presents the linear and manager-led designs as common starting points. Use the communication needs of the task to choose between them. The campaign report can follow a fixed handoff from research through design to writing. If the team needs another round of research or new artwork, a manager can decide which specialist should act next. [Video 5.5 · Communication patterns for multi-agent systems][v5-5] · [PDF pages 24–27](slides/agentic_workflows_M5_learner.pdf#page=24)

<details>
<summary>View original slides 24–27</summary>

[![Module 5, slide 24 of 30. Communication patterns for multi-agent systems.](slides/module-5/24.webp)](slides/agentic_workflows_M5_learner.pdf#page=24)  
*Slide 24 of 30 · Communication patterns for multi-agent systems*

[![Module 5, slide 25 of 30. Linear communication among the three marketing specialists.](slides/module-5/25.webp)](slides/agentic_workflows_M5_learner.pdf#page=25)  
*Slide 25 of 30 · Linear communication among the three marketing specialists*

[![Module 5, slide 26 of 30. Communication through a marketing manager.](slides/module-5/26.webp)](slides/agentic_workflows_M5_learner.pdf#page=26)  
*Slide 26 of 30 · Communication through a marketing manager*

[![Module 5, slide 27 of 30. A deeper hierarchy and an all-to-all network.](slides/module-5/27.webp)](slides/agentic_workflows_M5_learner.pdf#page=27)  
*Slide 27 of 30 · A deeper hierarchy and an all-to-all network*

</details>

### 5.6 Conclusion

Ng closes by returning to evals and error analysis as skills to keep using. Reflection gives an output another pass. Tools bring in observations and actions. Planning and specialist roles expand the range of requests a workflow can handle. Evidence from actual runs tells you which of those additions pays off.

Revisit the research agent with one question. If its report misses an important finding, was the source absent from search, discarded during selection, or overlooked by the writer? The same symptom suggests three different fixes. Being able to tell them apart is a practical test of what you learned. [Video 5.6 · Conclusion][v5-6] · [PDF pages 28–29](slides/agentic_workflows_M5_learner.pdf#page=28)

<details>
<summary>View original slides 28–30</summary>

[![Module 5, slide 28 of 30. Conclusion.](slides/module-5/28.webp)](slides/agentic_workflows_M5_learner.pdf#page=28)  
*Slide 28 of 30 · Conclusion*

[![Module 5, slide 29 of 30. The five groups of ideas covered in the course.](slides/module-5/29.webp)](slides/agentic_workflows_M5_learner.pdf#page=29)  
*Slide 29 of 30 · The five groups of ideas covered in the course*

[![Module 5, slide 30 of 30. End of Module 5.](slides/module-5/30.webp)](slides/agentic_workflows_M5_learner.pdf#page=30)  
*Slide 30 of 30 · End of Module 5*

</details>

> **Self-check.** The sunglasses campaign writer has the artwork but cannot explain which trend it illustrates. Which handoff should you inspect? In the linear design, the writer should receive the original research as well as the designer’s visuals. In the manager-led design, the manager can request the missing evidence before reviewing the report.

**Practice, assessment, and reading.** The customer-service lab explores a retail agent that handles inventory questions and transactions. The market-research lab follows work across a team of specialists. The final graded assignment combines a planner with research, writing, and editing roles to produce a report. The module also contains a quiz and an acknowledgments reading. [Module 5 transcript][t5]

## Sources

Andrew Ng teaches *Agentic AI* for DeepLearning.AI. These notes follow the five learner slide decks and use English transcripts for spoken examples and demos. DeepLearning.AI says the videos receive corrections after the slides are released. The welcome draws on the video, since the first deck opens with a cover and then moves directly to the next lesson. Benchmark scores, timings, and prices are examples from the slides. The explanations and self-checks are written in original wording.

| Course material | Where to find it |
| --- | --- |
| Syllabus and video order | [DeepLearning.AI course](https://www.deeplearning.ai/courses/agentic-ai/) · [DeepLearning.AI syllabus on Coursera](https://www.coursera.org/learn/dlai-agentic-ai) |
| Original slide credits | DeepLearning.AI, *Agentic AI* learner slide decks by Andrew Ng, published October 16, 2025. The five PDF attachments are the original files. The inline images reproduce each entire PDF page. [Publisher’s collection](https://community.deeplearning.ai/t/agentic-ai-lecture-notes/881566) · [Educational sharing guidelines](https://community.deeplearning.ai/guidelines) · [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) |
| English video transcripts | [Module 1][t1] · [Module 2][t2] · [Module 3][t3] · [Module 4][t4] · [Module 5][t5] |
| Instructor materials | [Official lecture slide collection](https://community.deeplearning.ai/t/agentic-ai-lecture-notes/881566) · [Course research agent](https://github.com/https-deeplearning-ai/agentic-ai-public) |
| Andrew Ng on the design patterns | [Reflection](https://www.deeplearning.ai/the-batch/agentic-design-patterns-part-2-reflection/) · [Tool use](https://www.deeplearning.ai/the-batch/agentic-design-patterns-part-3-tool-use/) · [Planning](https://www.deeplearning.ai/the-batch/agentic-design-patterns-part-4-planning/) · [Multi-agent collaboration](https://www.deeplearning.ai/the-batch/agentic-design-patterns-part-5-multi-agent-collaboration/) |
| Companion descriptions of lab goals | [Lab guide](https://davutemrah.github.io/GenAI_Repo/agentic-labs.html) |

[t1]: https://linguista.cn/library/courses/andrew-ng-agentic-ai/lec-01/?tab=insights
[t2]: https://linguista.cn/library/courses/andrew-ng-agentic-ai/lec-02/?tab=insights
[t3]: https://linguista.cn/library/courses/andrew-ng-agentic-ai/lec-03/?tab=insights
[t4]: https://linguista.cn/library/courses/andrew-ng-agentic-ai/lec-04/
[t5]: https://linguista.cn/library/courses/andrew-ng-agentic-ai/lec-05/
[v1-1]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/pu5xbv/welcome!
[v1-2]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/nae3i1/what-is-agentic-ai%3F
[v1-3]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/zqs9ty/degrees-of-autonomy
[v1-4]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/k2vehc/benefits-of-agentic-ai
[v1-5]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/bvuwkr/agentic-ai-applications
[v1-6]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/moivygo8/task-decomposition%3A-identifying-the-steps-in-a-workflow
[v1-7]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/46yh5j/evaluating-agentic-ai-(evals)
[v1-8]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/rm9bg7/agentic-design-patterns
[v2-1]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/shknq1/reflection-to-improve-outputs-of-a-task
[v2-2]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/uz37v2/why-not-just-direct-generation%3F
[v2-3]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/moivym/chart-generation-workflow
[v2-4]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/vtzr25/evaluating-the-impact-of-reflection
[v2-5]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/txqmf0/using-external-feedback
[v3-1]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/3s0czq/what-are-tools%3F
[v3-2]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/79cpry/creating-a-tool
[v3-3]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/154qpw/tool-syntax
[v3-4]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/a4gs14/code-execution
[v3-5]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/x7jowg/mcp
[v4-1]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/pu5xbl/evaluations-(evals)
[v4-2]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/2ftglp/error-analysis-and-prioritizing-next-steps
[v4-3]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/0kbds1/more-error-analysis-examples
[v4-4]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/fwxyds/component-level-evaluations
[v4-5]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/ldf4ci/how-to-address-problems-you-identify
[v4-6]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/154qpa/latency%2C-cost-optimization
[v4-7]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/hl2aj7/development-process-summary
[v5-1]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/jcl177/planning-workflows
[v5-2]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/wr78er/creating-and-executing-llm-plans
[v5-3]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/egr0a8/planning-with-code-execution
[v5-4]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/608l3n/multi-agentic-workflows
[v5-5]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/gymk4l/communication-patterns-for-multi-agent-systems
[v5-6]: https://learn.deeplearning.ai/courses/agentic-ai/lesson/qjhixk/conclusion
