Transaction Archaeology
Open-source economic intelligence: connect where open-source money flows with the software the world depends on.
![Track](https://img.shields.io/badge/track-Blockchain%20%26%20Web3-6f42c1)
![Event](https://img.shields.io/badge/Clash%20of%20Commits-2026-1f6feb)
![Team](https://img.shields.io/badge/team-Bob__The__Builders-2ea043)
![Python](https://img.shields.io/badge/python-3.9-3776ab)
![Solidity](https://img.shields.io/badge/solidity-EVM-363636)
![License](https://img.shields.io/badge/license-MIT-lightgrey)
> **Our idea:** Connect open-source funding records with software dependency data to find funding gaps and reveal economic risks across the open-source ecosystem.
Project status at a glance
We use these labels to make it clear what you can try today and what is still being developed.
✅ Implemented — working code is available in this repository.
🟡 Partial — some parts work, but the feature is not complete.
⬜ Planned — designed for a future development phase.
Table of contents
The project in a minute
The problem
How our approach is different
How it works
Features
Economic Dependency Score
Example
System architecture
Technology stack
Getting started
Command reference
Demo walkthrough
Generated reports and local data
Evidence and provenance
Evaluate the project in 3 minutes
Design decisions
Security and current limitations
Tests
Roadmap
Who can use it
Repository structure
Team and contribution
---
The project in a minute
Open-source software is used everywhere, but the money that supports it is spread across different places. Grants, sponsorships, foundation payments, and cryptocurrency transactions may all be recorded separately.
At the same time, software dependencies are listed in places such as GitHub and npm. This makes it difficult to answer a simple but important question:
Are the open-source projects that other software depends on receiving enough financial support?
Transaction Archaeology aims to answer that question by bringing financial information and software dependency data together.
What works today
The current Python-based prototype includes:
Connection to a local EVM blockchain using Ganache.
Blockchain and wallet information.
ETH transfers between Ganache accounts.
Transaction history and wallet-based searches.
Forward and backward multi-hop fund-flow tracing.
Wallet relationship graphs and centrality metrics.
Transfer and transaction-fee analytics.
CSV, JSON, TXT, and PNG report generation.
A local wallet identity registry with evidence requirements.
GitHub repository search and inspection.
npm package information and a bounded dependency graph.
What is planned
The next development stages include:
Importing grant, Open Collective, and foundation funding records.
Connecting financial and software data in one unified graph.
Implementing the Economic Dependency Score (EDS).
Building a dependency failure simulator.
Adding a web interface using React, React Flow, and D3.js.
Planned features are labelled throughout this README so they are not confused with working features.
---
The problem
Open-source projects often receive support from several different sources. For example, a project might receive a grant from a foundation, sponsorship from a company, and donations through cryptocurrency.
Meanwhile, information about software dependencies is stored separately in repositories and package registries.
This creates four problems:
Problem	Why it matters
Funding is spread across different platforms	It is difficult to see how much support a project receives.
Funding data and dependency data are separate	Organisations may not know whether important dependencies are financially supported.
Important packages may have very few maintainers	A project can become a single point of failure.
Funding claims may lack evidence	It is difficult to verify whether a project is actually underfunded.
A simple example
Imagine an application that depends on a small open-source package maintained by one developer. Hundreds of other repositories also depend on that package.
The developer has only a small amount of documented funding and eventually stops maintaining it. The applications that depend on it may then face security or reliability problems.
The warning signs may have been visible earlier: the package was widely used, had very few maintainers, and had limited documented funding.
Transaction Archaeology aims to connect these signals so organisations can investigate potential risks earlier.
---
How our approach is different
Existing tools are useful, but each focuses on a particular part of the problem.
Tool	What it focuses on	What Transaction Archaeology adds
Etherscan	Blockchain transactions	Connects funding flows with software dependencies.
deps.dev	Package and dependency information	Adds a financial sustainability perspective.
OpenSSF Scorecard	Repository security	Adds economic sustainability indicators.
Arkham Intelligence	Wallet analysis and attribution	Applies financial investigation to open-source software.
CHAOSS	Open-source project health	Connects project health with funding evidence and dependency importance.
Grant platforms	Individual grants and awards	Adds dependency relationships and downstream impact.
Our contribution is the connection between funding evidence, dependency importance, and economic risk in one investigation workflow.
---
How it works
Transaction Archaeology looks at two connected networks.
1. The economic network
This network represents funding relationships and money movement.
```text
Foundation
    |
 Treasury
    |
  Project
    |
  Wallet
    |
Contributor
```
It helps investigate questions such as:
Where does project funding come from?
Which wallets are involved in a transaction?
How does money move between wallets?
Which funding relationships have supporting evidence?
2. The software network
This network represents how software projects depend on one another.
```text
Application
    |
Repository
    |
 Package
    |
Dependency
    |
Maintainer
```
It helps identify:
Which applications use a package?
Which packages are widely depended on?
Who maintains a package?
Which repositories could be affected if a package fails?
3. Connecting the networks
The long-term goal is to connect these two networks and analyse their relationships.
For example:
A foundation funds a project.
The project maintains a repository.
The repository publishes a package.
Other applications depend on that package.
The system must also record how each relationship is supported:
A repository manifest can provide evidence of a package relationship.
A grant record can provide evidence of a funding relationship.
A wallet-to-person relationship needs separate identity evidence.
A wallet transfer alone does not prove that a particular developer received a grant. The platform keeps verified facts separate from inferred relationships.
---
Features
1. Cross-Ecosystem Economic Graph — 🟡 Partial
The goal is to show financial relationships and software dependencies together.
Users should be able to investigate which organisations fund projects and which projects produce software that other applications depend on.
Available now: Blockchain, GitHub, and npm data collection paths are available.
Still planned: A unified graph that connects the financial and software relationships.
2. Multi-Hop Fund Flow Attribution — ✅ Implemented
This feature follows transfers across multiple wallets.
For example:
```text
Wallet A → Wallet B → Wallet C → Wallet D
```
It supports forward tracing, backward tracing, and path discovery between two wallets.
The system classifies the results as:
Confirmed transfer: The transfer appears in a mined block.
Unknown destination: An outgoing transfer has no matching incoming transfer in the investigated data.
Inferred path: A possible sequence of transfers, not proof of ownership or payment purpose.
Tracing includes hop and depth limits and handles cycles.
Current limitation: Cross-chain tracing and off-chain payment reconciliation are not implemented.
3. Economic Dependency Score (EDS) — 🟡 Specified, scoring engine planned
EDS is designed to estimate the potential economic vulnerability of an open-source package.
It considers the package's importance, maintenance workload, maintainer concentration, security exposure, and documented funding.
The scoring concept is explained in the EDS section.
4. Dependency Failure Simulator — ⬜ Planned
This feature is intended to simulate what could happen if a package is removed, abandoned, or compromised.
It will identify affected repositories, dependency depth, and the potential impact across the ecosystem.
The existing npm dependency walker provides a starting point for this work.
5. Funding Inequality Detector — ⬜ Planned
This feature will compare a package's documented funding with its importance in the software ecosystem.
It aims to highlight packages that are widely depended on but may have limited financial support.
It requires funding data collection and the EDS engine.
6. Evidence and Provenance — 🟡 Partial
The platform records where information came from and how it should be interpreted.
The current wallet identity registry requires at least one HTTP(S) evidence URL before a wallet record can be marked as verified.
Records can preserve information such as:
Transaction hashes.
Source URLs.
Package versions.
Retrieval timestamps.
Evidence classifications.
Still planned: Anchoring report digests in a Solidity smart contract. This is not deployed yet.
7. Intelligent Funding Recommendations — ⬜ Planned
This feature will use the platform's analysis to highlight dependencies that may deserve additional funding.
Recommendations will be based on factors such as dependency importance, funding coverage, maintenance burden, and risk.
The feature depends on the EDS and funding inequality components.
---
Economic Dependency Score (EDS)
Popularity alone does not tell us how important a package is. A package with fewer downloads may still be essential to a group of important projects.
The Economic Dependency Score is designed to consider several factors rather than relying only on popularity.
[
EDS = f(I, M, C, S, F)
]
Symbol	Factor	What it measures
I	Dependency importance	Number of dependents, dependency depth, and graph centrality.
M	Maintenance burden	Open issues, release activity, review workload, and maintenance pressure.
C	Maintainer concentration	How much work depends on the top contributor and how many active maintainers exist.
S	Security exposure	Known advisories and exposure through dependency paths.
F	Funding coverage	Documented funding compared with estimated maintenance needs.
Intended scoring approach
Each factor is intended to be normalised to a score from 0 to 100. The factors will then be combined using configurable weights.
Funding coverage will be inverted so that lower funding coverage increases the potential risk score.
The intended result is a 0–100 score where a higher value indicates greater potential economic vulnerability.
Possible classifications are:
Low
Moderate
Elevated
High
The weights and classification thresholds still need calibration.
Important: EDS is intended as a decision-support signal. It is not an audited financial measurement, a project valuation, or proof that a maintainer is owed a particular amount. Each result should include its input values and evidence so it can be reviewed or challenged.
---
Example
Consider three open-source projects:
Project	Documented funding	Dependency importance
Project A	$100,000	Medium
Project B	$5,000	Very high
Project C	$50,000	Low
Projects A and C both depend on Project B.
Project B is also used by many other repositories, and its maintenance activity is concentrated among very few contributors.
This may indicate that:
Project B is important to the ecosystem.
Its documented funding is comparatively low.
Its maintenance depends on a small number of people.
Other projects could be affected if it becomes inactive.
The platform would flag Project B for further investigation and possible funding prioritisation.
A blockchain explorer can show transfers. A dependency tool can show software relationships. The goal of Transaction Archaeology is to connect those views.
---
System architecture
The project is organised into four main stages.
```mermaid
flowchart TB
    subgraph L1["1. Data Collection"]
        A1["Ethereum / Ganache"]
        A2["GitHub REST API"]
        A3["npm Registry API"]
        A4["Grant and funding records (planned)"]
    end

    subgraph L2["2. Data Processing"]
        B1["Transaction extraction"]
        B2["Dependency mapping"]
        B3["Funding normalisation (planned)"]
    end

    subgraph L3["3. Intelligence"]
        C1["Fund-flow tracing"]
        C2["Graph analysis"]
        C3["Economic Dependency Score (planned)"]
        C4["Failure simulation (planned)"]
        C5["Funding gap detection (planned)"]
    end

    subgraph L4["4. Investigation Output"]
        D1["CSV / JSON / TXT / PNG reports"]
        D2["Evidence records"]
        D3["React visualization (planned)"]
    end

    L1 --> L2 --> L3 --> L4
```
Collected information is stored with its source and retrieval time. Derived results, such as transaction paths and graph metrics, are kept distinguishable from directly observed facts.
---
Technology stack
Layer	Technology	Purpose	Status
Programming language	Python 3.9	Main application and intelligence engine	✅
Blockchain	Ethereum / EVM	Transaction data	✅
Local blockchain	Ganache	Local development and testing	✅
Smart contracts	Solidity	Evidence digest anchoring	⬜
Blockchain integration	Web3.py	Connects Python to an EVM chain	✅
Blockchain explorer API	Etherscan	Public transaction enrichment	⬜
Repository data	GitHub REST API	Repository, contributor, and activity data	✅
Package data	npm Registry API	Package details and dependency data	✅
Graph analysis	NetworkX	Graph traversal, paths, and centrality	✅
Data analysis	Pandas	Transaction totals, fees, and wallet activity	✅
Local storage	JSON / CSV	Local records and outputs	✅
Database	PostgreSQL	Unified financial and dependency data	⬜
Reports	CSV / JSON / TXT / PNG	Investigation reports	✅
Frontend	React.js	Web interface	⬜
Visualization	React Flow / D3.js	Interactive graphs	⬜
Ethereum is one possible source of funding information, not the whole financial ecosystem. Grants, sponsorships, and foundation payments are also important and will be included as those sources are integrated.
---
Getting started
Requirements
Python 3.9
Ganache running at `http://127.0.0.1:7545`
Dependencies listed in `requirements.txt`
Note: Menu options 10–12 can run without a blockchain connection. Options 1–8 require Ganache. The menu can still open if Ganache is unavailable.
Windows — PowerShell
```powershell
py -3.9 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python main.py
```
Windows — Command Prompt
Activate the environment with:
```bat
.venv\Scripts\activate.bat
```
Then install the dependencies and run:
```bat
python -m pip install -r requirements.txt
python main.py
```
macOS / Linux
```bash
python3.9 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```
Optional GitHub token
Set `GITHUB_TOKEN` if you want a higher GitHub API rate limit.
---
Command reference
Run `python main.py` to open the menu.
Option	Feature	What it does	Status
1	Chain status	Shows connection, chain ID, network ID, latest block, accounts, and balances.	✅
2	Wallet explorer	Shows balances and on-chain activity for an address.	✅
3	Transfer ETH	Sends ETH between unlocked Ganache accounts.	✅
4	Transaction ledger	Displays transaction history and supports wallet searches.	✅
5	Fund flow trace	Traces transfers forward and backward and finds paths between wallets.	✅
6	Relationship graph	Builds a wallet graph and calculates centrality metrics.	✅
7	Analytics	Summarises transfers, gas fees, and wallet activity.	✅
8	Report generation	Creates investigation reports in the `reports/` folder.	✅
9	Exit	Closes the application.	✅
10	Wallet identity registry	Lists and updates local identity records; verification requires an evidence URL.	✅
11	GitHub intelligence	Searches repositories and inspects a repository by `owner/name`.	✅
12	npm intelligence	Retrieves package information and a bounded dependency graph.	✅
The npm dependency walk is currently limited to depth 2 and 50 packages.
Private keys are not read or displayed. Transfers use accounts unlocked by Ganache and are intended for local-chain demonstrations.
---
Demo walkthrough
To demonstrate the current prototype, start a fresh Ganache workspace with its default funded accounts.
Select 1 to check the chain connection, chain ID, block height, accounts, and balances.
Select 3 to create sample transfers:
Account 0 → Account 1: 10 ETH
Account 1 → Account 2: 6 ETH
Account 2 → Account 3: 2 ETH
Account 0 → Account 4: 1 ETH
Account 3 → Account 1: 0.5 ETH
Select 2 and 4 to inspect wallet balances and the transaction ledger.
Select 5 to trace transfers from Account 0, trace backwards from Account 3, and find paths between them.
Select 6 and 7 to view graph metrics and transaction analytics.
Select 8 to generate the report files.
Select 10 to add a wallet record. Try verifying it without evidence, then add an evidence URL and verify it.
Select 12 to retrieve a bounded dependency graph for an npm package.
Accounts 2 and 3 act as intermediate wallets in this example. The tracing feature follows the observed transfers, while the report distinguishes confirmed transactions from inferred paths.
Account labels such as `Acct#0` refer only to Ganache account positions. They do not identify the people who control those accounts.
---
Generated reports and local data
Selecting option 8 creates the following files in `reports/`:
File	Contents
`transactions.csv`	Transaction history and metadata
`wallet_analysis.csv`	Wallet balances, activity, and flow totals
`investigation_report.txt`	Text summary of the investigation
`investigation_data.json`	Structured transaction and investigation data
`wallet_graph.png`	Wallet relationship graph, when Graphviz is available
Local records are stored in `data/`. Wallet identity records are stored in:
```text
data/wallet_identities.json
```
The current prototype does not require PostgreSQL, Docker, or a cloud service to run.
---
Evidence and provenance
Transaction Archaeology separates observed information from claims that are based on analysis.
Evidence level	Meaning	Example
On-chain verified	Information can be checked against a mined block.	Transaction hash, block, and transfer value.
Source verified	Information is supported by an external source.	Grant record or repository manifest.
Inferred	A result is calculated from available information and may need review.	Multi-hop path, centrality, or future EDS result.
Unverified	A claim has no supporting evidence yet.	A wallet label entered by a user.
Records can retain transaction hashes, source URLs, package versions, and retrieval timestamps.
The wallet identity registry requires at least one HTTP(S) evidence URL before a record can be marked as verified.
Smart-contract anchoring of report digests is planned. The current prototype does not yet anchor report digests on-chain.
Important: An address or an observed transfer does not prove who owns a wallet or why a payment was made.
---
Evaluate the project in 3 minutes
Run the test suite:
```bash
python -m unittest discover -s tests
```
Start the application:
```bash
python main.py
```
You can inspect the npm intelligence feature without starting Ganache:
```text
12 → enter a package name → view the dependency graph
```
To try the blockchain investigation flow, start Ganache and use:
```text
1 → 3 → 5 → 8
```
Then open:
```text
reports/investigation_report.txt
```
What to look for
Evaluation area	Where to look
Problem and motivation	The problem
Technical implementation	Features and Command reference
Working demonstration	Demo walkthrough
Main innovation	Economic Dependency Score
Evidence and limitations	Evidence and provenance and Security and current limitations
Future development	Roadmap
---
Design decisions
Local blockchain first: Ganache provides a repeatable environment for testing transactions without using real funds.
Evidence levels: The project labels information by its evidence source instead of presenting every relationship as confirmed.
Bounded API requests: The npm dependency walk is limited to depth 2 and 50 packages to keep requests manageable. It should be treated as a sample, not a complete dependency history.
Observed facts stay separate from analysis: Derived values do not overwrite the original collected information.
CLI before web interface: The investigation logic is developed and tested before adding a graphical interface.
---
Security and current limitations
Please keep the following limitations in mind when running or evaluating the prototype:
The blockchain workflow is intended for local and development chains. Do not use the transfer function with real funds.
Private keys are not read, stored, or printed by the application.
Public API results are bounded samples and may not represent complete histories.
Maintenance status uses GitHub's last-push timestamp as an estimate; it does not guarantee that a project is actively maintained.
Multi-hop paths and graph relationships do not prove wallet ownership or payment purpose.
Ganache account labels identify account positions, not real-world entities.
EDS is a planned triage indicator, not a financial audit.
Wallet identity records are stored in local JSON and are not encrypted at rest.
Cross-chain tracing and off-chain payment reconciliation are not currently supported.
---
Tests
Run the test suite with:
```powershell
python -m unittest discover -s tests
```
The tests cover chain helpers, fund-flow tracing, graph construction, analytics, and storage, including the wallet verification rule.
GitHub and npm API workflows are currently checked manually using live API requests.
---
Roadmap
Phase	Work	Status
1	Ganache, Web3.py, and NetworkX investigation core	✅ Complete
2	GitHub and npm dependency intelligence	✅ Complete, bounded scope
3	Grant records, Open Collective, and funding normalisation	⬜ Planned
4	PostgreSQL and unified financial/dependency graph	⬜ Planned
5	EDS engine, failure simulator, and Solidity digest anchoring	⬜ Planned
6	Improved reports and optional React / React Flow / D3 interface	⬜ Planned
Current prototype
The working prototype supports real transactions on a local Ganache chain, wallet investigation, multi-hop tracing, graph analysis, evidence-gated wallet identity records, GitHub and npm intelligence, and report generation.
Next development stage
Add funding-source data and connect it to the existing software dependency information.
Long-term goal
Build a unified platform for funding intelligence, dependency risk analysis, failure simulation, and evidence-backed funding recommendations.
---
Who can use it?
User	Potential benefit
Open-source foundations	Compare funding distribution with dependency importance.
Grant programmes	Find important projects that may have low funding coverage.
Technology companies	Understand sustainability risks in their software supply chains.
Security teams	Identify potentially fragile dependency paths.
Open-source maintainers	Make funding needs easier to explain with evidence.
Researchers	Study the financial structure of open-source ecosystems.
---
Repository structure
```text
main.py                     CLI entry point and menu
blockchain.py               RPC connection, chain queries, and transfers
investigation.py            Tracing, path discovery, and graph metrics
analytics.py                Transfer totals, fees, and wallet activity
reports.py                  CSV / JSON / TXT / PNG report generation
storage.py                  Local records and wallet identity verification
github_intel.py             Repository search and activity inspection
npm_intel.py                Package metadata and bounded dependency walk
tests/                      Unit tests
data/                       Local records (git-ignored)
reports/                    Generated reports (git-ignored)
```
---
Team and contribution
Team: Bob_The_Builders  
Event: Clash of Commits 2026  
Track: PS-BLK-03 — Blockchain & Web3
Issues and pull requests are welcome. Please keep the status labels accurate when adding features. If a feature is only partly implemented, label it 🟡 Partial rather than ✅ Implemented.
Run the test suite before submitting a pull request.
License
This project is licensed under the MIT License.
---
Transaction Archaeology — making the money behind open-source software easier to trace, understand, and investigate.
