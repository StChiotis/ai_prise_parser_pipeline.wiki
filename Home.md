# Welcome to the AI Prise Parser Pipeline Wiki 👉🏼 [Medium Article Link Here]()

## 🚀 The Idea
**Automating daily chores with AI.**

While exploring ideas to automate daily tasks I realized a significant gap existed in the data landscape.

This project explores the potential of using AI to solve a common problem: _**finding supermarket discounts in the Netherlands.**_

### The Problem
For a data-driven world, it was surprising to find that there was no accessible, structured database for supermarket discounts in the Netherlands (NL).

### The Solution
I decided to build a pipeline using **OpenAI's API** and **Python** to map these discounts. 

This project serves as an **educational asset** and an open-source experiment, demonstrating how to build enterprise-grade data pipelines on a personal laptop.

---

## 📂 Repository Overview
This repository contains the code to:
1.  **Extract** data from Dutch supermarket PDFs.
2.  **Transform** it using GPT-4 Vision.
3.  **Load** it into a structured SQL database.

---

## 🛠️ The Starter Pack
You can replicate this project entirely for **€0** (excluding OpenAI API usage). We utilize industry-standard tools that are free for development.

| Component | Tool | Description |
| :--- | :--- | :--- |
| **The Logic** | [Python](https://www.python.org/) | The language of data. Free and open-source. |
| **The Workspace** | [VS Code](https://code.visualstudio.com/) | Lightweight, extensible editor perfect for local notebooks. |
| **The Database** | [SQL Server Dev Edition](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) | Enterprise-grade SQL engine, free for development. |
| **The AI** | **OpenAI API** | The intelligence engine. Requires an API key. |

---

## 🏗️ Architecture Decisions
### Why this stack?
*   **SQL Server**: This provides real-world experience with connection strings, schema management, and SQL dialects.
*   **Python & VS Code**: The standard for modern data engineering.
*   **OpenAI API**: Utilized for its Vision capabilities to parse unstructured PDF data into structured JSON/SQL formats.

---