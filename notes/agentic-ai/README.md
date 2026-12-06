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

Each numbered section corresponds to one video in course order. Each module ends with an original self-check and a guide to its labs, quizzes, and readings. [Official course outline](https://www.deeplearning.ai/courses/agentic-ai/) · [Transcript and course sources](#sources)

## Module 1. Introduction to agentic workflows

Suppose a customer emails, “Where’s my order?” Writing a courteous reply is one task. Discovering which order they mean and checking whether it shipped are two others. An agentic workflow gives those tasks separate steps, with information passing between them. The design question is how much of that sequence you can settle in advance.

### 1.1 Welcome

Ng opens with applications that require several kinds of work, including customer support and research. A fluent model can write a convincing paragraph about an order. A useful support system also needs the right customer record and an accurate delivery status. That gap explains the emphasis on development habits throughout the course. Examine real results, find specific failures, and decide how to tell whether a change helped. [Video 1.1 · Welcome!][v1-1]

### 1.2 What makes a workflow agentic?

A **large language model (LLM)** can draft, interpret, or revise text. In an agentic workflow, an application uses a model across a sequence of steps, alongside ordinary software and sometimes a human reviewer. An early result becomes input for the next decision. An outline can expose an unanswered question, a search can supply evidence, and an editor can send a draft back for revision.

The course’s research agent demonstrates this with a question about starting a rocket company. The important intermediate products are the search results, selected evidence, outline, and draft. Each gives the next step something concrete to work with. [Video 1.2 · What is agentic AI?][v1-2]

### 1.3 Degrees of autonomy

**Autonomy** describes which decisions the developer delegates. A research workflow might always run a web search before drafting. It gains some autonomy if it can choose between news, research papers, and general websites. It gains more if it can decide that the first search was inadequate, change direction, and search again.

These designs offer different amounts of control. For a routine invoice, a known sequence is easy to test. For an unfamiliar research question, choosing sources as evidence emerges can be valuable, although two runs may follow different paths. [Video 1.3 · Degrees of autonomy][v1-3]

### 1.4 Why use several steps?

Separate steps can improve quality, save waiting time, and make components easier to replace. The lecture uses **HumanEval**, a benchmark for programming tasks, to illustrate quality. An older model inside an iterative workflow could outperform a newer model answering directly in that particular comparison. That result gives a reason to test workflow design as well as model choice.

A research agent illustrates the other benefits. Once it has several independent articles to fetch, it can retrieve them at the same time. If it consistently finds poor sources, the developer can change the search service and keep the writing stage. [Video 1.4 · Benefits of agentic AI][v1-4]

### 1.5 How applications differ in difficulty

An invoice processor follows a fairly stable route. It reads a document, decides whether it is an invoice, extracts fields such as supplier and due date, and records them. An order-status assistant adds a lookup. A general retail assistant faces more possible paths because a question about availability needs different information from a return request.

Ng also demonstrates a browser agent looking for a flight. Here the system must interpret what is on the screen before choosing its next action. A useful way to estimate difficulty is to ask how many decisions depend on something the system will only discover while working. [Video 1.5 · Agentic AI applications][v1-5]

### 1.6 Breaking a task into workable steps

Describe how a person would do the job, then name the input and output of each step. For an order inquiry, that might mean extracting an order number, retrieving the corresponding record, and composing a reply from the record. The lookup belongs to a database tool. Interpreting an informal email is a good candidate for a language model. If the inquiry arrives as a voice message, a speech-recognition model can supply the transcript.

Try this test on any vague instruction. If “write the report” keeps producing a disjointed answer, divide it into drafting, checking the argument, and revising. If a step requires information the system never receives, identify where that information will come from. [Video 1.6 · Task decomposition: Identifying the steps in a workflow][v1-6]

### 1.7 Evaluating the result

An **evaluation**, or **eval**, is a repeatable check on work you care about. Read early outputs before choosing what to measure. If support emails unexpectedly name a competitor, you can count how often that happens on a fixed set of requests. If the concern is the quality of a research report, a reviewer needs criteria for what a good report contains.

An **end-to-end** check examines the final answer. A **component** check examines one step, such as whether the correct order was found. The sequence of intermediate results is the **trace**. Reading it can explain why an otherwise polished answer failed. [Video 1.7 · Evaluating agentic AI (evals)][v1-7]

### 1.8 Four recurring design patterns

| Pattern | Decision it helps with | Example in a research report |
| --- | --- | --- |
| Reflection | What should change in this draft? | An editor identifies a conclusion that the evidence does not support. |
| Tool use | What outside information or action is needed? | A search tool retrieves a paper the model has never seen. |
| Planning | Which steps will answer this particular question? | The agent decides to compare two studies before writing. |
| Multi-agent collaboration | Who should handle each part, and what should they pass on? | A researcher hands source notes to a writer, who sends a draft to an editor. |

A single workflow can use all four. Reflection and tool use are easy to recognize in the example above. Planning enters when the model chooses a route, and collaboration enters when roles have distinct responsibilities. [Video 1.8 · Agentic design patterns][v1-8]

> **Self-check.** A library assistant reads a question, always searches the catalogue, and drafts a reply. Where does it have autonomy? The developer fixed the order of work. The model still chooses search terms and wording. Letting it decide whether to check a second catalogue would delegate one more decision.

**Practice and readings.** The optional setup reading prepares a local environment for the ungraded labs. In *Try the research agent*, follow one question through to a finished report and look for the point where sources were selected. The module also includes a quiz and a reading that introduces the learner forum. [Course research agent](https://github.com/https-deeplearning-ai/agentic-ai-public) · [Module 1 transcript][t1]

## Module 2. Reflection design pattern

An editor can improve a draft more easily when given a precise question. “Can the reader compare the two years?” is more actionable than “Make the chart better.” This module follows a review from the first draft through revision, then asks whether the second pass earned its cost.

### 2.1 Giving a draft a second pass

**Reflection** gives a model its earlier output and asks it to inspect and improve it. For an email, the writer can focus on answering the customer, then a second pass can check the tone and any promises the message makes. The same model can do both jobs with different instructions. A different reviewer can be useful when the task calls for a skill such as visual inspection.

Keep the original request alongside the draft. Otherwise a review might polish a sentence and miss that the customer’s main question was never answered. [Video 2.1 · Reflection to improve outputs of a task][v2-1]

### 2.2 When direct generation is enough

A direct request produces an answer in one pass. **Zero-shot** means the prompt supplies no worked examples. **Few-shot** means it includes examples of the desired behavior. Those terms describe what goes into a prompt. Reflection describes what happens after an initial answer exists.

The lecture’s suggested domain names make the distinction tangible. Generating names and judging how easily someone could pronounce each one are different jobs. Set criteria for the reviewer, such as pronunciation and unintended meanings. For a support email, a similarly focused instruction would be “Check each promise against the order record. Rewrite any sentence that promises more than the record supports.” Compare the revision with the first attempt before deciding whether the extra pass is worthwhile. [Video 2.2 · Why not just direct generation?][v2-2]

### 2.3 Reviewing the chart the reader sees

The chart task compares first-quarter coffee sales in 2024 and 2025. The initial stacked bars made the year-to-year comparison awkward. A **multimodal** reviewer, a model that can inspect images as well as text, received the rendered chart along with the instructions that produced it. The revision separated the years so the viewer could compare them more readily.

Try reading such a chart as a customer would. Can you tell which series represents each year? Can you see the larger value at a glance, or do you have to estimate the length of a segment halfway up a bar? The finished picture reveals problems that a description of the intended chart can miss. [Video 2.3 · Chart generation workflow][v2-3]

### 2.4 Measuring the benefit of reflection

Compare the original and revised approaches on the **same requests**. For database questions, write down the expected answers and check the result returned by each query. Different queries can produce the same correct answer. For charts, several designs may be equally defensible, so a single reference image would be a poor answer key.

Use a **rubric**, a set of explicit checks. Can the reader identify the units? Are the series distinguishable? Does the chart answer the comparison that was requested? A model can apply these checks as an **LLM judge**. A series of yes-or-no judgments is easier to inspect than a vague score out of five. Check a sample of the grader’s decisions yourself, then decide whether the quality gain justifies another model call. [Video 2.4 · Evaluating the impact of reflection][v2-4]

### 2.5 Bringing outside evidence into the review

A reviewer can miss the same thing the writer missed. **External feedback** supplies a new observation. A word counter can report how far a caption exceeds its limit. A trusted reference can settle a disputed date. A database can report what happened when it tried to run a proposed query.

The choice of feedback matters. A query can run successfully and still return the wrong month’s sales. The execution result helps diagnose one kind of failure. A known answer or a check on the selected dates helps diagnose the other. When further prompt edits stop helping, look for an observation that would let a reviewer catch the remaining error. [Video 2.5 · Using external feedback][v2-5]

> **Self-check.** A chart is legible, but a month is missing. What would help the reviewer find out why? Give it the list of months in the source data alongside the chart. It can then distinguish a missing label or plotting error from a month for which the dataset contains no observations.

**Practice and assessment.** The chart lab applies visual critique to a first draft. The SQL lab uses reflection on questions answered from a database. SQL is the language used to request data from relational databases. The graded writing lab develops a draft, critique, and revision cycle for an essay, the first stage of the research agent. The module also includes a quiz. [Module 2 transcript][t2]

## Module 3. Tool use

A model can explain how time zones work. To answer “What time is it in Auckland right now?” it needs a clock. Tool use connects the language part of a request to a source of facts or a service that can carry out an action.

### 3.1 What a tool adds

A **tool** is an operation the application makes available to the model. It can retrieve information, perform a calculation, or change something outside the conversation. Many tools use a service’s **application programming interface (API)**, the operations it offers to other software. A calendar assistant might check availability for a proposed time and only then ask the calendar service to create an event. A question about the wording of an invitation may need neither tool.

There are two decisions here. The developer selects the tools the assistant is allowed to use. Within that set, the model can decide which tool fits the request and whether it needs another result before answering. [Video 3.1 · What are tools?][v3-1]

### 3.2 From a model request to a real result

Follow the Auckland question through one exchange. The model identifies the clock tool and supplies the time zone. The application recognizes the request, calls the clock, and sends the returned time back into the conversation. The model can then present that observation in a friendly sentence.

**Arguments** are the inputs to a tool, such as the time zone. The **result** is what the tool actually returned. Keeping the request and result separate makes a failed lookup visible. A message asking a calendar service to create an event is evidence of an attempt. The service’s response tells you whether it succeeded. [Video 3.2 · Creating a tool][v3-2]

### 3.3 Describing tools so the model can use them

A **schema** is a structured description of an operation. The tool name identifies it, a description explains when to use it, and its parameters say which inputs it accepts. “Time zone” is more useful when the description explains the expected format. A model that understands the request can still make an unusable call if the input is ambiguous.

The lecture uses the aisuite library to build these descriptions from function documentation and manage repeated requests for tools. A turn limit bounds the exchange. Whether the application manages the steps itself or a library handles them, each returned observation must reach the model before it can inform the answer. [Video 3.3 · Tool syntax][v3-3]

### 3.4 Code execution as a general-purpose tool

A calculator with one operation per button illustrates a design limit. Every new kind of calculation could require another tool. An execution tool gives the model a more flexible option. It can describe a computation in a programming language and ask a separate runtime to carry it out, then use the result in its answer.

That flexibility changes what the application is allowing. A narrow calculator only performs its advertised calculation. A general runtime can potentially reach files or other services. The lecture introduces a **sandbox**, an isolated environment that restricts what the generated computation can access. The design should match the access needed for the task. [Video 3.4 · Code execution][v3-4]

### 3.5 Model Context Protocol (MCP)

**MCP** gives applications and external services a common way to describe and access capabilities. An AI application acts as a **host**. Its **client** connects to a **server**, which can offer tools or expose resources such as documents. An application can discover which tools a connected server offers and what inputs each expects. This helps developers reuse a service’s integration across assistants.

Consider an assistant answering questions about changes proposed to a GitHub repository. A server can offer an operation for listing those proposals, called pull requests. The assistant can use the returned list as evidence. What it can retrieve depends on what the server exposes and what its connection is permitted to access. [Video 3.5 · MCP][v3-5] · [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture)

> **Self-check.** A clock tool returns a valid London time for a question about Wellington. What should you inspect first? Look at the time zone in the tool request. If the model supplied London, the mistake happened before the clock ran. If it supplied the correct zone for Wellington, inspect how the tool interpreted that input and how the assistant presented the result.

**Practice and assessment.** One lab turns ordinary functions into model-facing tools. The email-assistant lab combines tools to handle a mailbox request. The graded research lab adds web and academic-paper search to the writing workflow, then reviews and formats the report. The module quiz covers tool use. [Module 3 transcript][t3]

## Module 4. Practical tips for building agentic AI

Suppose a research report omits the most important paper on its topic. Making the writer more eloquent might hide the problem. Inspecting the search terms, retrieved sources, and final draft can reveal where the evidence disappeared. This module teaches how to turn that observation into a test and use it to choose the next improvement.

### 4.1 Designing evaluations

Start with a working version and inspect a small set of realistic cases. Ng suggests that roughly 10–20 examples can be a useful first pass. If an invoice reader repeatedly confuses the issue date with the due date, label the due dates and measure how many it gets right. Add cases as experience reveals what the first set missed.

Two questions determine the kind of eval you need. Can a fixed rule judge the result, or does it require interpretation? Does each input need its own reference answer, sometimes called **ground truth**?

| How the output is scored | A reference for each case | One standard across cases |
| --- | --- | --- |
| A fixed rule | Compare the extracted due date with the verified date on that invoice. | Count the words in a caption and check the shared length limit. |
| A model using criteria | Compare a report with an expert’s list of topics that *this* report should cover. | Score every chart with the same visual-clarity rubric. |

Check that the metric agrees with informed human judgment. A length check can catch an overlong caption while saying nothing about how persuasive it is. [Video 4.1 · Evaluations (evals)][v4-1]

### 4.2 Finding the step worth fixing

Collect runs with unsatisfactory final answers and inspect their traces. In the research agent, read the search terms, the results the search service returned, the sources selected, and the report. One recorded step within a trace is often called a **span**. Compare each step with what a competent person could have produced **from the same input**. A source selector can choose only among the candidates it receives.

Make a simple tally with one row per failed run and a column for each suspected cause. Frequent failures with a plausible fix are good places to spend effort. If good queries repeatedly bring back weak sources, look at the search service and its settings. [Video 4.2 · Error analysis and prioritizing next steps][v4-2]

### 4.3 Applying error analysis to invoices and email

For an incorrect invoice date, inspect the converted document first. If the due date disappeared during conversion, improve document reading. If both dates survived and the model chose the issue date, work on field extraction. The same final error can have either cause.

Trace a bad customer email in the same way. Did the assistant request the wrong record? Was the record itself inaccurate? Did the writer misstate a correct result? A single failed case may have several contributing errors, so the percentages can add up to more than 100%. Also record the denominator. A share of *failed emails* answers a different question from a share of *all emails*. [Video 4.3 · More error analysis examples][v4-3]

### 4.4 Testing one component at a time

If search is the problem, try a test that ends when search returns. For several questions, ask an expert to identify useful sources. Suppose one question has five known relevant sources. Search returns four items, three of which are on that list. Its **precision** is 3 out of 4, the share of returned items that are relevant. Its **recall** is 3 out of 5, the share of known relevant items found. The **F1 score** combines both measures and falls when either is poor.

This shorter test makes small differences easier to see because drafting and editing cannot introduce variation. Once search improves, rerun the complete workflow. A better source list only helps the reader if the report actually uses it. [Video 4.4 · Component-level evaluations][v4-4]

### 4.5 Matching a fix to the failure

For a retrieval problem, try changing the search date range, number of results, or search provider. In **retrieval-augmented generation (RAG)**, the system retrieves passages for the model to use when composing an answer. The size of each passage affects whether the model sees enough context. Judge candidate changes on the same cases.

For a model step, the options are different. Clarify the instruction, give the model a worked example, try another model, or split an overloaded task into smaller decisions. The lecture uses redacting personal details to show how models differ in following instructions. Fine-tuning means training a model further on examples. It costs more effort and is an option when simpler changes leave a persistent, measured gap. [Video 4.5 · How to address problems you identify][v4-5]

### 4.6 Reducing waiting time and cost

**Latency** is how long the user waits. Track it separately from the cost of a run. A slow retrieval service can dominate elapsed time while a long final draft accounts for most of the bill. Timing each stage and estimating its charges tells you where changing the system would make a noticeable difference.

Independent downloads can run together. A faster or smaller model may be adequate for extracting search terms, even if writing the report benefits from a more capable one. Model charges often depend on the amount of text sent and generated, measured in units called **tokens**. A search service may instead charge per request. Ng’s usual sequence is to establish acceptable output quality first, then optimize expensive or slow steps and rerun the quality checks. [Video 4.6 · Latency, cost optimization][v4-6]

### 4.7 A development process you can repeat

Build a first version that completes the task. Read its outputs and traces, turn recurring problems into end-to-end checks, and use error analysis to decide which component needs its own test. Move between these activities as the system matures. Early on, reading a handful of traces may teach you more than adding instrumentation everywhere.

For the missing-paper example, record the omission, test whether search can retrieve the paper, and then check whether the revised report uses it appropriately. That last check reconnects the engineering change to the outcome the reader needed. [Video 4.7 · Development process summary][v4-7]

> **Self-check.** Of 40 invoices, eight have a wrong due date. Six of those eight have readable dates in the source text and a field-selection error. How big is that problem? It accounts for 6 of 8 failures (75%) and affects 6 of 40 invoices (15%). The first figure helps prioritize a fix. The second describes its reach across the sample.

**Practice and assessment.** The research-workflow lab isolates the search step and measures the share of returned sources that come from preferred domains. A result from a trusted domain can still be irrelevant to the question, so inspect examples alongside the score. The module also includes a quiz. [Module 4 transcript][t4]

## Module 5. Patterns for highly autonomous agents

Some requests arrive in too many forms for a developer to prescribe every step. Planning lets the model propose a route once it sees the request. Multi-agent collaboration gives parts of the work to specialists. These are separate choices. A team can follow a fixed sequence, and one agent can make a plan on its own.

### 5.1 Planning a workflow

A shopper wants round sunglasses that are in stock and cost less than $100. To answer, a retail assistant needs product descriptions, inventory, and prices. The planner receives the goal and a list of available operations. It can narrow the catalogue by shape, check availability, and compare the prices of the remaining items. A request to return a purchase would need a different route.

After planning, each step receives the information it needs from earlier steps. For instance, the stock lookup needs the identities of the products that matched the requested shape. Inspecting that handoff helps explain why a plausible-looking plan can still fail. [Video 5.1 · Planning workflows][v5-1]

### 5.2 Making a plan executable

A person may understand “check the cheap ones next.” An application needs to know which operation to perform, what “the cheap ones” refers to, and what information to pass along. A structured plan records the step, its purpose, the tool, and the inputs in predictable places.

The lecture uses **JSON** and also discusses **XML**, two formats for representing structured information. An executor can read a plan in either format and carry out its steps in sequence. A list written in everyday language may leave step boundaries or inputs ambiguous. Even a correctly formatted plan can choose the wrong operation. Reviewing the proposed actions and inspecting the returned results test two different parts of the workflow. [Video 5.2 · Creating and executing LLM plans][v5-2]

### 5.3 Expressing a plan as a computation

Imagine answering “Which month sold the most hot chocolate?” from a year of coffee transactions. With only small, single-purpose tools, an assistant might filter and total each month separately. With an execution environment, it can express the whole calculation together. Select the hot-chocolate sales, group them by month, count the purchases, and compare the totals.

This approach is called **code as action**. It is especially useful for repeated or conditional operations on data. The course discusses research where it improved performance on the tasks tested. The answer still depends on choosing the right measure. Counting purchases answers a different question from adding up revenue. The execution environment also needs appropriately limited access. [Video 5.3 · Planning with code execution][v5-3] · [Study discussed in the lesson](https://proceedings.mlr.press/v235/wang24h.html)

### 5.4 Dividing work among agents

A marketing team makes the idea concrete. A researcher investigates potential customers, a designer prepares visual material, and a writer combines the evidence and visuals into a brochure. Each **agent** has a role, instructions, and access to relevant tools. Several roles can use the same underlying model.

The useful design decision is what each role hands to the next. The writer needs the actual findings and usable artwork to produce a brochure. A fixed sequence can handle a predictable job. A manager agent can also assign another round of research or design when the first handoff leaves a gap. A research role with a clearly defined output can serve more than one project. [Video 5.4 · Multi-agentic workflows][v5-4]

### 5.5 Choosing who communicates with whom

| Communication pattern | How work moves | What to watch for |
| --- | --- | --- |
| Linear | A sequence of specialists passes work forward. | Each handoff must include what the next role needs. |
| Manager and specialists | One manager assigns tasks, receives results, and decides what happens next. | The manager needs enough context to brief each specialist. |
| Deeper hierarchy | A specialist can delegate again, for example to a fact-checker. | Each extra handoff adds another place where context can be lost. |
| All-to-all | Agents can message one another directly. | The path is less predictable, and reconstructing a decision can take more work. |

Ng presents the linear and manager-led designs as common starting points. Use the communication needs of the task to choose between them. A standard brochure has a natural handoff between research and writing. A campaign with several rounds of revision may need someone to decide which specialist should act next. [Video 5.5 · Communication patterns for multi-agent systems][v5-5]

### 5.6 Conclusion

Ng closes by returning to evals and error analysis as skills to keep using. Reflection gives an output another pass. Tools bring in observations and actions. Planning and specialist roles expand the range of requests a workflow can handle. Evidence from actual runs tells you which of those additions pays off.

Revisit the research agent with one question. If its report misses an important finding, was the source absent from search, discarded during selection, or overlooked by the writer? The same symptom suggests three different fixes. Being able to tell them apart is a practical test of what you learned. [Video 5.6 · Conclusion][v5-6]

> **Self-check.** Two researchers can gather rental prices and population figures independently. When should the writer start comparing them? After both have supplied figures for the same places and time periods. Gathering evidence can run in parallel. If the periods differ, a manager can request a correction before the writer draws a conclusion.

**Practice, assessment, and reading.** The customer-service lab explores a retail agent that handles inventory questions and transactions. The market-research lab follows work across a team of specialists. The final graded assignment combines a planner with research, writing, and editing roles to produce a report. The module also contains a quiz and an acknowledgments reading. [Module 5 transcript][t5]

## Sources

Andrew Ng teaches *Agentic AI* for DeepLearning.AI. The numbered video links open the publisher’s lessons, where signed-out visitors are prompted to log in. The English transcripts used for these notes are public transcriptions hosted by Linguista. The explanations and study questions on this page are written in original wording.

| Course material | Where to find it |
| --- | --- |
| Syllabus and video order | [DeepLearning.AI course](https://www.deeplearning.ai/courses/agentic-ai/) · [DeepLearning.AI syllabus on Coursera](https://www.coursera.org/learn/dlai-agentic-ai) |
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
