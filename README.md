# 🍔 Building the Hamburger Store with .NET Aspire & Microsoft Agent Framework
 
In this hands-on workshop, you’ll design, build, and run an intelligent burger restaurant powered by **.NET Aspire**, **Microsoft Agent Framework**, and **Azure AI**.
By day’s end, you’ll have a fully working **multi-agent system** where agents collaborate to take orders, cook burgers, approve specials, and delight customers.
 
---
 
## 🕘 Agenda (8 h Total)
 
| ⏰ Time | 🧭 Topic |
|:--:|:--|
| **09:00 – 09:30** | Welcome & Setup ✅ |
| **09:30 – 11:15** | **Morning Block — Learn the Foundations** <br>Modules 1–3 · Intro to Agents · Tools & Actions · RAG + Azure AI Search |
| **11:15 – 12:30** | **Morning Hands-On — Front-Desk Agent & Menu Tools** |
| **12:30 – 13:30** | 🍽️ Lunch |
| **13:30 – 15:15** | **Afternoon Block — Advanced Scenarios** <br>Modules 4–6 · MCP + Kitchen Ops · Human-in-the-Loop · Multi-Agent Workflows |
| **15:15 – 15:45** | ☕ Break |
| **15:45 – 18:00** | **Afternoon Hands-On — Chef Agent & Multi-Agent System Integration** |
| **18:00** | Wrap-Up & Showcase 🎉 |
 
---
 
## 🎓 Detailed Agenda
 
### 🕘 09:00 – 09:30 · Welcome & Setup
- 🧭 Workshop goals & flow
- 💻 Environment setup (.NET Aspire, Azure, VS Code/VS)
- 🍔 Hamburger Store scenario overview
- 🚀 Architecture preview (agents, tools, MCP, workflows)
 
---
 
## 🌞 Morning Block – Learn the Foundations (09:30 – 11:15)
 
### 🧩 Concepts Deep Dive
**Module 1 – Introduction to Agents**
- Microsoft Agent Framework basics
- Agents, prompts, instructions
- Completion vs. planning agents
- Running agents inside Aspire
 
**Module 2 – Tools & Actions**
- Tools API & invocation pipeline
- Designing tool boundaries
- State and memory basics
 
**Module 3 – RAG + Azure AI Search**
- RAG concepts
- Azure AI Search basics
- Retrieval prompts & index planning
 
☕ **Break 10:45 – 11:15**
 
---
 
## 👨‍💻 Morning Hands-On (11:15 – 12:30)
 
### 🧠 Labs
- Create solution setup in Aspire
- Build the **Front-Desk Agent** (menu chat + order collection)
- Implement **Menu Service** and **Reservation Tool**
- Register & secure tools in Aspire
- Upload menu docs to Azure AI Search for semantic retrieval
 
**🍔 Milestones**
- 🧠 Customer interaction agent online
- 🍟 Agent can take reservations and orders
- 🧀 Rich menu answers via RAG
 
🍽️ **Lunch Break 12:30 – 13:30**
 
---
 
## 🌇 Afternoon Block – Advanced Scenarios (13:30 – 15:15)
 
### 🔧 Concepts Deep Dive
**Module 4 – MCP + Kitchen Ops**
- MCP Server host & client
- Exposing local systems securely
- Connecting MCP tools to agents
 
**Module 5 – Human-in-the-Loop**
- Approval patterns & policies
- Governance flows for special orders
 
**Module 6 – Multi-Agent Workflows (New)**
- Sequential vs. concurrent coordination
- Agent-to-Agent (A2A) communication
- Workflow orchestration patterns in Agent Framework
 
☕ **Break 15:15 – 15:45**
 
---
 
## 🍳 Afternoon Hands-On (15:45 – 18:00)
 
### 🧑‍🍳 Labs
- Build **Kitchen MCP Server** (`prepareRecipe()`, `checkIngredients()`)
- Create **Chef Agent** to handle orders from Front-Desk Agent
- Add **Approval System** for exotic burgers (Wagyu, etc.)
- Introduce **Quality-Check**, **Payment**, and **Feedback Agents**
- Orchestrate an end-to-end multi-agent workflow:
Front-Desk → Chef → Quality → Payment → Feedback
- Optional: add light logging & trace collection via Aspire
 
**🍔 Final Milestones**
- 🔪 Chef agent cooks orders
- ✅ Manager approves specials
- 🔗 Agents collaborate seamlessly
- 🎯 Full multi-agent burger system running in Aspire
 
---
 
## 🎉 18:00 – Wrap-Up & Showcase
- Demo each team’s Burger Store 🍔🧠
- Q&A and best practices
- Share reference repos & next steps
 
---
 
## 💡 Optional Add-Ons
- 🍺 **Beverages Tool** – mock beer taps
- 🍟 **Inventory Agent** – supplier MCP (APIM scenario)
- 🧾 **Bill-Splitting Logic** – group orders
- 🍰 **Dessert-Only Agent** – fun bonus module
 
---
 
**Enjoy building your intelligent Hamburger Store — now with full multi-agent collaboration! 🍔🤖**
