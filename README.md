Home Desk Agent

A small local agentic AI project that runs entirely on your laptop — no paid APIs required. The agent is built in Python and uses a locally hosted LLM (via Ollama) to decide when to call tools (task manager, PDF summarizer, planner, etc.). It demonstrates a compact Plan → Act → Observe agent loop suitable for learning and experimentation.

Features

Add, list, and complete tasks (saved in data/tasks.json).

Quick daily planning (creates 50-minute focus blocks starting at 09:00).

Summarize PDFs dropped into data/inbox_pdfs/.

Start simple focus timers (informational).

Write timestamped journal entries to data/journal.md

Prerequisites

Python 3.10+

Ollama (local model runtime)

Basic familiarity with the terminal/PowerShell

The project is designed to run fully offline once a model is pulled to Ollama. No cloud API keys are required.
