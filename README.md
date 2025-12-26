# Interactive Digital Forensics Case Lab (MVP)

## Overview
The Interactive Digital Forensics Case Lab is an exhibition-focused project
that allows users to solve a real digital forensic case through a
story-driven, guided investigation.

Instead of simulating results, the system integrates **real digital forensic tools**
and executes them in a controlled environment, allowing users to perform
authentic forensic analysis while learning the reasoning behind each step.

The experience is designed to be accessible to non-technical visitors,
while still demonstrating correct digital forensics methodology.

---

## How the Project Works

1. **Case Introduction**
   - The user is presented with a short case narrative.
   - A claim is made (e.g., an image proves a specific event).
   - The user’s goal is to verify whether the claim is true.

2. **Evidence Locker**
   - The user is given access to digital evidence (MVP: one image file).
   - Evidence is read-only and cannot be modified.

3. **Tool Selection**
   - The system provides a limited set of forensic tools.
   - Each tool includes a short explanation of what it does and when it should be used.

4. **Real Forensic Analysis**
   - When a tool is selected, it is executed in the backend using real forensic software
     (e.g., ExifTool, Steghide).
   - Tool execution is sandboxed and controlled.
   - Raw output is captured and processed.

5. **Result Interpretation**
   - Key forensic findings are highlighted and explained in simple language.
   - Discovered clues are added to a case log.

6. **Case Resolution**
   - The user submits a final conclusion based on the evidence.
   - The system evaluates the conclusion and explains the correct forensic reasoning.

---

## MVP Scope

- One forensic case
- One evidence type (image)
- Two real forensic tools:
  - ExifTool (metadata analysis)
  - Steghide (steganography detection)
- Guided, story-driven investigation flow

---

## Safety and Isolation

- All forensic tools run inside a sandboxed environment.
- Evidence files are read-only.
- Users cannot execute arbitrary commands or upload files.
- The system is designed to be stable for continuous exhibition use.

---

## Technologies Used

- Ubuntu 22.04 (Virtual Machine)
- Python 3.10+
- Streamlit (UI)
- Docker (sandboxing)
- ExifTool
- Steghide

---

## Project Status

This repository contains the MVP version of the project.
Once the MVP is stable, the system is designed to be extended with:
- Additional forensic tools
- More evidence types
- Multiple investigation scenarios
