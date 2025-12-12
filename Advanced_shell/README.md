Tasks Overview
Task 0 — API Request Automation

Fetch Pikachu’s data using curl, save to data.json, log errors to errors.txt.

Task 1 — Extract Pokémon Data

Use jq, awk, and sed to extract:

Name

Type

Height

Weight

And print:

Pikachu is of type Electric, weighs 6kg, and is 0.4m tall.

Task 2 — Batch Data Retrieval

Fetch multiple Pokémon:

Bulbasaur

Ivysaur

Venusaur

Charmander

Charmeleon

Store each in pokemon_data/<name>.json.

Task 3 — Summarize Pokémon Data

Generate:

CSV report (pokemon_report.csv)

Average height

Average weight

Using awk.

Task 4 — Error Handling & Retry Logic

Add retry (up to 3 attempts) for failed API calls and log errors.

Task 5 — Parallel Data Fetching

Fetch all Pokémon in parallel using:

Background processes (&)

Tracking PIDs ($!)

wait to ensure all complete

🧠 Real-World Application

This project mirrors real ETL/ELT pipelines used by DevOps and Data Engineers:

Extract → API calls (curl)

Transform → parse & clean JSON (jq, awk, sed)

Load → save JSON/CSV for BI tools

Such workflows are common when integrating with SaaS APIs (Salesforce, Twitter, Shopify, etc.)

🚀 How to Run
Fetch a single Pokémon:
./fetchOnePokemon-0x00 pikachu

Parse Pikachu’s data:
./data_extraction_automation-0x01

Fetch multiple Pokémon:
./batchProcessing-0x02

Generate CSV summary:
./summaryData-0x03

Run parallel data fetching:
./batchProcessing-0x04

👥 Manual Review Requirements

To pass manual checker:

✔ All required files must exist
✔ Scripts must run without errors
✔ Output format must match examples
✔ Code must follow Bash best practices

⭐ Author

Ivy — ALX ProDev Student (2025)