# Mohamed Khaled

**Computer Engineering senior at The American University in Cairo. I work on hardware security and the security of AI systems.**

My main research is on protecting the configuration of FPGAs. I work on a small unit that checks and loads the bitstream, with keys that come from Physical Unclonable Functions (PUFs) at boot instead of being stored on the device. I also attack and defend applications built on language models. I am applying to graduate programs for Fall 2027.

## Research interests

- **FPGA configuration security:** secure bitstream loading that is small enough for small FPGAs.
- **PUFs and hardware identity:** keys and identities from the chip itself, and how machine learning attacks them.
- **Hardware Trojan detection:** finding Trojans without a golden model, by comparing a chip against itself over time.
- **AI security:** limiting what a language model agent can do after it has been tricked.

## Research experience

**Research Assistant, The American University in Cairo** (Jun 2025 to present)
- Working on an open source programming management unit (PMU) that secures the configuration of open source embedded FPGAs, with keys generated from PUFs. Paper in preparation.
- Designed, simulated and compared PUF candidates on area, reliability and uniqueness.

**Research Intern, CyShield** (Nov 2026 to present)
- Working on AI agents that review source code to find bugs and logic flaws.

**Undergraduate thesis with Microsoft mentorship** (Feb 2026 to Dec 2026)
- Team thesis on [temporal reasoning in small language models](https://github.com/Abdallah-Afifi/temporal-news-reasoning), using fine tuning and retrieval. I worked on the fine tuning and evaluation side. Paper in preparation.

## Selected projects

### Hardware

**[Arbiter PUF modeling attack](https://github.com/mmohamedkhaled/arbiter-puf-modeling-attack)** (Python)
How well do simple changes protect an Arbiter PUF from a known machine learning attack? Over 30 simulated PUFs, logistic regression predicts 99.3% of new responses. XOR masks do not help, and a secret permutation stops only an attacker who assumes the standard bit order. Simulation only.

**[RISC-V RV32I processor](https://github.com/GM-Sniper/RISCV32I-CPU)** (Verilog, team of three)
Single cycle CPU that runs on a Basys 3 board with an Artix-7 FPGA.

### AI security

**[NileAir secure agent](https://github.com/mmohamedkhaled/nileair-secure-agent)** (Python, team of five)
Customer service agent for a fictional airline, where the model proposes and ordinary code decides. We ran 21 attacks 20 times each on one main model and saw 0 breaches in 420 runs. I built the agent harness, the model client and the web app.

**[AI security labs](https://github.com/mmohamedkhaled/ai-security-labs)** (Python)
Attacks and defenses for five small apps: prompt injection, poisoned documents, unsafe model output, MCP tools and coding agents. Each defense is tested on attacks and on normal work.

**[LLM language jailbreak study](https://github.com/mmohamedkhaled/llm-language-jailbreak-study)** (Python)
Do models still refuse a harmful request when it is written in a code? A defensive study on five open models. The labels are automatic and provisional until my human review is done.

### Networks, systems and quantum

**[Attack graph analysis](https://github.com/mmohamedkhaled/attack-graph-analysis)** (Python)
Finds the cheapest attack path in a network and the smallest set of hosts that blocks every path. It extends a group course project.

**[Q Horizon 2026](https://github.com/mmohamedkhaled/Q-Horizon-2026)** (Python, team of four)
Compares small simulated quantum classifiers with classical models on five kinds of data. We found no general quantum advantage. I worked on the core study and the follow up analyses.

**[RescueMesh](https://github.com/mmohamedkhaled/rescuemesh-rs)** (Rust, team of six)
Fault tolerant system for simulated campus emergencies, with three peers that agree through Paxos and no leader. I worked on the directory, discovery and presence.

<details>
<summary>Smaller projects</summary>

- **[cksumx](https://github.com/mmohamedkhaled/cksumx):** C++17 command line tool and library for file checksums.
- **[Hill cipher](https://github.com/mmohamedkhaled/hill-cipher):** C++17 implementation with a known plaintext attack that recovers the key.
- **[Cybersecurity 101](https://github.com/mmohamedkhaled/cybersecurity-101):** short Python scripts that each teach one idea in cryptography, hashing or number theory.
- **[RansomVault Lab](https://github.com/mmohamedkhaled/RansomVault-Lab):** teaching tool that shows how hybrid encryption works, on local test files only.
- **[LPM](https://github.com/mmohamedkhaled/LPM-Rust):** Linux process manager in Rust, team of three.

</details>

Many of these projects were built with help from AI coding tools. The project READMEs give the details.

## Industry experience

**Information Security Intern, Groupe SEB** (Jul 2026 to Sep 2026)
- Carried out an authorized security audit of a web application.
- Worked on an internal Python penetration testing toolkit and on hosting language models locally.

**Full Stack Engineer Intern, Xanadu Group** (Jun 2026 to Sep 2026, remote)
- Built the group website with Next.js and a Node.js backend.

**AI Engineering Intern, Eden MEA** (Jan 2026 to Feb 2026)
- Built a financial data pipeline (n8n, AWS RDS) and an orchestration layer for AI agents.

## Education

**The American University in Cairo:** B.Sc. in Computer Engineering, minor in Mathematics (2022 to 2027). GPA 3.77/4.00. USAID Merit Award. Dean's List.

**University of Central Florida:** exchange semester (Spring 2025).

## Skills

| Area | Tools |
|---|---|
| Hardware | Verilog, Vivado, Yosys, OpenFPGA, Icarus Verilog, cocotb |
| Hardware security | PUFs, fuzzy extractors, secure bitstream loading |
| Security | Penetration testing, LLM red teaming, OWASP Top 10, CVSS v3.1 |
| Machine learning | PyTorch, Hugging Face, LoRA, RAG |
| Languages | Python, C++, C, Rust, SQL, TypeScript |

## Leadership

**President, Enactus AUC** (Jun 2025 to present). Project director for two years before that.

## Contact

[mohamedabdelfatah572@aucegypt.edu](mailto:mohamedabdelfatah572@aucegypt.edu) · [LinkedIn](https://www.linkedin.com/in/mohamed-khaled-3ba258322/)
