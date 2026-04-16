# Liquid CEQA: The Open Contracting Data Pipeline

## Overview
**Liquid CEQA** is an open-source initiative to transform California Environmental Quality Act (CEQA) records into "liquid" data. By mapping fragmented government documents to the **Open Contracting Data Standard (OCDS)**, we enable programmatic analysis of infrastructure costs, consultant performance, and permitting timelines.

This project focuses on bridging the gap between **CEQANet metadata** and the **underlying financial contracts** found in agency board records and Public Records Act (PRA) returns.

## Project Goals
1. **Normalize:** Convert messy PDF contracts and board letters into OCDS-compliant JSON.
2. **Link:** Use the State Clearinghouse Number (SCH#) as a universal join-key across legal and financial datasets.
3. **Analyze:** Provide an LLM-ready dataset for policy research and cost benchmarking.

## Data Strategy
We follow a phased approach to data acquisition:
- **Phase 1 (Current):** Extracting "Award" data from publicly available Board of Supervisors/Planning Commission agendas.
- **Phase 2:** Automated PRA (Public Records Act) requests for final invoices and task orders.
- **Phase 3:** Integration with Transparent California and FI$Cal records.

## Repository Structure
- `/schemas`: OCDS-compliant JSON schemas with California-specific extensions.
- `/scrapers`: Python scripts for targeted agency board portals.
- `/extraction`: LLM prompts and logic for parsing PDFs into structured data.
- `/data`: Normalized OCDS releases (stored as Parquet/JSON).

## Getting Started
To contribute or run the analysis locally:
1. Clone the repo.
2. Install dependencies: `pip install -r requirements.txt`.
3. Set your OpenAI/Anthropic/Gemini API keys in `.env`.
4. Run the demo extractor: `python extraction/process_board_letter.py --file example.pdf`.

## Contributing
We welcome contributions from data scientists, policy wonks, and water utility experts. Please see `CONTRIBUTING.md` for our data standards and workflow.

---
*Built for the future of California infrastructure transparency. Developed to advance the CA public technology principles: https://argo-marketplace.github.io/future_of_california/*
