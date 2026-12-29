# A Multi-Agent System for Programming Assistance

A research and implementation project exploring a multi-agent system for programming assistance through **code review, debugging, testing, and error correction**. Done for my Advanced AI course, which I’m currently taking as part of my Master’s degree.

## Overview

This project investigates whether using multiple specialized agents can improve programming assistance by assigning different software-development tasks to separate agents.

The system is designed around four main roles:

* **Code Review Agent** — analyzes code and identifies potential errors or issues.
* **Testing Agent** — evaluates the code using test cases and reports test results.
* **Debugging Agent** — analyzes errors and investigates their possible causes.
* **Error Correction Agent** — uses the available feedback to suggest corrections to the code.

The project will evaluate the system experimentally using programming problems and predefined evaluation metrics.

## Research Goal

The main goal is to investigate the effectiveness of a multi-agent approach to programming assistance and compare its results with a baseline approach.

## Research Areas

* Multi-agent systems
* Large language models
* AI-assisted programming
* Code review
* Automated testing
* Debugging
* Error correction
* Software engineering

## Baseline

The project includes a single-agent baseline for Python code review, error detection, and correction. It uses a local language model to analyze code and generate a corrected solution.

- **Implementation:** [View baseline code](baseline/Baseline.ipynb)
- **Documentation:** [Baseline README](baseline/README.md)

## Multi Agent System

Multi-agent system for Python code review, error detection, debugging, and correction. It uses four specialized agents that collaborate to analyze code, investigate errors, generate corrections, and review the final solution to ensure the code correctness or generate more fixes depending on feedbacks.

- **Implementation:** [View multi-agent code](multi-agent-system/multi-agent-system.ipynb)
- **Documentation:** [Multi-agent README](multi-agent-system/README.md)

## Status

**Still Room for Improvement, Any advice or guidance is appreciated :).**
