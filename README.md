# Claude-Certified-Architect---Foundations-CCAO-F-
Claude Certified Architect - Foundations (CCAO-F)

**Claude Certified Architect – Foundations (CCAR-F) Hands-On Labs**

**Practical Python labs for the Claude Certified Architect – Foundations certification exam**
       
This repository contains 13 self-contained Jupyter notebooks that teach the architecture patterns tested on the Claude Certified Architect – Foundations (CCAR-F) exam. Each lab accompanies a chapter of the LearnGrid CCAR-F book and takes you from concept to working code: you study a pattern with diagrams, watch it run, build it yourself against automatic tests, and check your judgment with exam-style questions.

**[!NOTE]**

Every lab runs without an API key by default. A built-in simulation replays realistic Claude responses, so you can complete every exercise at no cost and switch to the live Claude API when you are ready.

**Contents**

•	Overview
•	Lab Catalog
•	Exam Domain Coverage
•	Learning Path
•	Getting Started
•	Simulation and Live Modes
•	Working Through a Lab
•	Repository Structure
•	Troubleshooting
•	Resources
•	Feedback
•	Disclaimer
•	Copyright

**Overview**
The CCAR-F certification validates that you can design production applications with Claude and make sound trade-offs across four core technologies: Claude Code, the Claude Agent Software Development Kit (SDK), the Claude Application Programming Interface (API), and the Model Context Protocol (MCP). The exam rewards practical judgment rather than memorized syntax, so these labs focus on building, testing and comparing real design decisions.

**At a Glance**

1. Notebooks	12 chapter labs (Labs 02 to 13) and 1 capstone
2. Hands-on exercises	45, each with an automatic test
3. Knowledge-check questions	39 exam-style questions with explanations
4. Diagrams and figures	45, embedded in the notebooks
5. Estimated time	About 13 to 16 hours in total
6. Cost	Free in simulation mode; live mode uses your Claude API credits
7. Lab numbers match the book’s chapter numbers.


Chapter 01 introduces the certification and the exam, so it has no lab.

**What You Will Learn**

•	Build agentic loops driven by stop_reason, and coordinate subagents in a hub-and-spoke system
•	Enforce business rules with hooks and prerequisite gates rather than prompt instructions
•	Design tool interfaces, structured error responses and team-wide MCP configurations
•	Configure Claude Code with CLAUDE.md files, rules, commands and skills, and run it in continuous integration and continuous deployment (CI/CD) pipelines
•	Write precise prompts, extract schema-compliant data, validate it, and process it in batches
•	Manage context in long sessions, and design escalation, human review and provenance tracking

**Lab Catalog**

Lab	Notebook	Exam Domain	What You Build	Exercises	Time	Level

02	Claude Platform Foundations for Architects
All (foundation)	Request building, stop-reason handling and token-growth estimates	3	45–60 min	Foundation

03	Agentic Loops and Task Decomposition
1	Tool execution, a complete agent loop and a prompt chain	3	60–75 min	Intermediate

04	Multi-Agent Orchestration and Subagent Context
1	Self-contained subagent prompts, parallel execution and coverage checks	3	60–75 min	Intermediate

05	Workflow Enforcement, Hooks and Session Management
1	A verification gate, a refund limit, data normalization and a handoff summary	4	60–75 min	Intermediate

06	Tool Interface Design, Error Responses and Tool Distribution
2	A tool linter, structured errors, empty-result handling and a distribution audit	4	60 min	Intermediate

07	MCP Integration and Built-in Tools
2	Environment variable expansion, secret detection, Glob and Grep, and the Edit uniqueness rule	4	60 min	Intermediate

08	Configuring Claude Code: CLAUDE.md, Rules, Commands and Skills
3	Frontmatter parsing, rule matching, load-order prediction and skill authoring	4	60–75 min	Intermediate

09	Claude Code Workflows: Plan Mode, Iterative Refinement and CI/CD
3	Mode selection, the pipeline command, safe output parsing and duplicate filtering	4	60 min	Intermediate

10	Prompting for Precision: Explicit Criteria, Few-Shot and Multi-Pass Review
4	A structured review prompt, precision measurement and a multi-pass plan	3	60 min	Intermediate
11	Structured Output, Validation and Batch Processing
4	A fabrication-resistant schema, validate-and-retry, batch submission and batch planning	4	75–90 min	Intermediate to advanced
12	Context Management for Long Sessions and Large Codebases
5	A case facts request, result trimming, input ordering and a resumable manifest	4	60 min	Intermediate
13	Reliability: Escalation, Error Propagation, Human Review and Provenance
5	Escalation logic, segment accuracy, stratified sampling, threshold calibration and provenance merging	5	75–90 min	Intermediate to advanced

**Capstone	A Customer Support Resolution Agent**
1, 2, 5	A complete support agent that combines the earlier patterns, plus open-ended extensions	Open-ended	45–60 min, plus extensions	Advanced

**Exam Domain Coverage**
The labs cover all five exam domains. Lab 02 builds the platform fundamentals that every domain depends on.

_Domain	Exam Weight	Labs_
1. Agentic Architecture and Orchestration	27%	03, 04, 05, Capstone
2. Tool Design and MCP Integration	18%	06, 07, Capstone
3. Claude Code Configuration and Workflows	20%	08, 09
4. Prompt Engineering and Structured Output	20%	10, 11
5. Context Management and Reliability	15%	12, 13, Capstone


The exam presents 60 scenario-based questions drawn from four of six production scenarios. The Capstone follows one of them, the Customer Support Resolution Agent. Domain weights and exam details reflect exam guide version 1.1 (effective November 2026); always confirm them against the current official exam guide.


**Getting Started**

__Requirements_

Requirement	Details

Python	Version 3.10 or later, which the Claude Agent SDK requires

Notebook environment	JupyterLab, Jupyter Notebook, VS Code with the Jupyter extension, or Google Colab
Python packages	anthropic, pydantic, pyyaml and claude-agent-sdk; the first code cell of each notebook installs them
Python skills	Functions, lists and dictionaries; async and await for Labs 04 and 05
Claude API key	Optional; needed only for live mode
You do not need to install the Claude Code command-line interface (CLI) separately. The Claude Agent SDK bundles the Claude Code runtime it uses.

_Set Up Locally_
Replace <your-username>/<repository-name> with the path of this repository.
macOS and Linux
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install --upgrade anthropic pydantic pyyaml claude-agent-sdk jupyterlab
jupyter lab
Windows (PowerShell)
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install --upgrade anthropic pydantic pyyaml claude-agent-sdk jupyterlab
jupyter lab
When JupyterLab opens, start with Lab_02_Claude_Platform_Foundations.ipynb and run the cells in order from top to bottom.

_Open in Google Colab_
1.	Go to colab.research.google.com, choose File > Open notebook, and select the GitHub tab.
2.	Paste the repository address and choose a notebook.
3.	Run the cells in Part 1. Simulation mode needs no further setup.


For live mode in Colab, add your key under Secrets (the key icon in the left sidebar) with the name ANTHROPIC_API_KEY, allow the notebook to access it, and run this cell before the configuration cell:

import os

from google.colab import userdata


os.environ["ANTHROPIC_API_KEY"] = userdata.get("ANTHROPIC_API_KEY")

Simulation and Live Modes

Each notebook has a configuration cell in Part 1 that selects the mode.

Mode	Setting	What Happens	Cost
Simulation (default)	LIVE = False	Demonstrations use a scripted stand-in for the Claude API, so every run is identical and easy to study	None; no API key needed

Live	LIVE = True	Demonstrations send real requests to the Claude API, and Claude’s answers vary from run to run	Billed to your Claude Console account

The exercise tests always use the simulated client, so they give the same result in both modes.
LIVE = False            # True: send demo requests to the real Claude API (needs ANTHROPIC_API_KEY)
RUN_AGENT_SDK = False   # True: also run the optional Claude Agent SDK examples (needs LIVE)

MODEL = "claude-sonnet-5-5"       # general reasoning and agent loops
FAST_MODEL = "claude-haiku-5-5"   # high-volume extraction and classification
Set Your API Key

1.	Create an API key in the Claude Console.
2.	Set it as an environment variable before you start Jupyter, because the notebook kernel reads its environment when it launches.


# macOS and Linux

export ANTHROPIC_API_KEY="your-api-key" 
# Windows PowerShell (current session)
$env:ANTHROPIC_API_KEY = "your-api-key"

3. Set LIVE = True in the configuration cell and run the notebook from the top.
[!WARNING] Never paste your API key into a notebook cell or commit it to the repository. Keep it in an environment variable or a secrets manager.
[!IMPORTANT] Live mode is billed to your Claude Console account, separately from any Claude.ai subscription. In Lab 11, live mode submits a real Message Batches request, which is billed at the batch rate and can take up to 24 hours to complete.

**Models**

Setting	Default Model	Used For
MODEL	claude-sonnet-5-5	General reasoning and agent loops
FAST_MODEL	claude-haiku-5-5	High-volume extraction, classification and forced tool use
Forced tool use (tool_choice set to any or to a named tool) returns a 400 error on Claude Opus 5.5 and Claude Sonnet 5.5, so the examples that force a tool call use FAST_MODEL.

**Optional Agent SDK Examples**

Labs 04 and 05 include examples that run real agents with the Claude Agent SDK: a coordinator that delegates to a subagent, and an agent whose refund hook blocks a call. These cells run only when LIVE and RUN_AGENT_SDK are both True. Lab 07 also uses the SDK, but only to define an in-process MCP tool, so it runs offline and needs no key.

**Complete an Exercise**

Each exercise states its goal, its requirements and a step-by-step approach. Replace raise NotImplementedError with your code, then run the test cell. The test reports one of three results:
… TODO  Exercise 6.2: not implemented yet. Complete the function, then run this cell again.
✘ FAIL  Exercise 6.2: <the reason the test failed>
✔ PASS  Exercise 6.2


**Answer a Knowledge Check**

Replace None with the letter of your answer in quotes, then run the cell again. A correct answer reveals a short explanation. The answers are stored in hashed form, so running the setup cells reveals nothing.
quick_check(
    "Q6.1",
    "...",
    {...},
    answer="B",   # ← your choice
)
Track Your Progress
Run progress() at any time to see which exercises pass, which fail and which you have not started.
Exercises passed: 3 of 4
Not started: 6.4


**Disclaimer**

These labs are independent study material and are not affiliated with or endorsed by Anthropic. Simulated responses are illustrative, and live responses vary. Exam details can change, so always check the current official exam guide before you sit the exam. Claude, Claude Code and related names are trademarks of their respective owners.
Copyright
Copyright © 2026 LearnGrid. All rights reserved.
