# Anna Brackat

Computer science student at Southern New Hampshire University (expected May 2028). Pharmacy technician at Amazon in Manchester, NH. I am looking for a software engineering internship or entry-level role.

I use the pharmacy bench as the source of the problems, not as a place to store patient data. Every pharmacy-domain project below runs on **100% synthetic data**—no real patients, no protected health information (PHI), and no live workplace systems. I build small, testable tools and verify the domain rules before the UI.

## SynRx Synthetic Pharmacy Suite

| Project | Stack | What a reviewer should look at |
| --- | --- | --- |
| [benchline](https://github.com/Annabr04/benchline) | Kotlin, Jetpack Compose | Fill-line state machine in a pure Kotlin domain module. NDC padding, look-alike guards, and pharmacist-only release; domain tests run in GitHub Actions with no emulator. |
| [vialcount](https://github.com/Annabr04/vialcount) | Kotlin, Jetpack Compose | Blind cycle-count workbench. Variances outside allowance require a recount, and only a lead can accept them; domain tests run without an emulator. |
| [synrx-workbench](https://github.com/Annabr04/synrx-workbench) | Python, FastAPI, Docker | Deterministic CLI and read-only FastAPI service that generates and validates synthetic pharmacy-training shift events (`SYN-` SKUs, initials only). |
| [lasa-guard](https://github.com/Annabr04/lasa-guard) | Python | Look-Alike / Sound-Alike (LASA) drug-name confusion risk workbench using Levenshtein distance, weighted phonetic similarity, and integer risk tiers. |
| [synlot-core](https://github.com/Annabr04/synlot-core) | C++17, CMake | Library and CLI for synthetic pharmacy-training identifiers and compact length-prefixed training-event journals, with tests and benchmarks. |

## High-Integrity Systems

| Project | Stack | What a reviewer should look at |
| --- | --- | --- |
| [ct01](https://github.com/Annabr04/ct01/tree/beta/audit-chain) | C++, CMake | `audit_chain` beta: integrity-checked audit log writer and offline verifier with design spec. Synthetic data and test-only keys; not for real PHI, production, or pilot use. |
| [huffman-compressor-cpp](https://github.com/Annabr04/huffman-compressor-cpp) | C++, CMake | Deterministic 15-bit length-limited Huffman compressor with golden-vector tests, sanitizer CI, and round-trip integrity checks (CT-01 entropy-stage reference). |

## Backend & Automation

| Project | Stack | What a reviewer should look at |
| --- | --- | --- |
| [fastapi-inventory-demo](https://github.com/Annabr04/fastapi-inventory-demo) | Python, FastAPI, SQLite | Local CRUD inventory API with JWT authentication on write endpoints, Ruff linting, and pytest CI. |
| [task-management-api](https://github.com/Annabr04/task-management-api) | Python, FastAPI, SQLAlchemy | Small task REST API with SQLAlchemy, SQLite persistence, and pytest CI. |
| [expense-tracker-cli](https://github.com/Annabr04/expense-tracker-cli) | Python, Typer, SQLite | Command-line expense tracker with integer-cents storage, in-place schema migration, monthly summaries, and CSV export. |
| [API-Testing-Suite-Postman-Newman-](https://github.com/Annabr04/API-Testing-Suite-Postman-Newman-) | Postman, Newman, Docker | Automated API test collection against the public ReqRes API with HTML reporting and scheduled CI runs. |

## Research in progress

- [glasses-free-3d-multi-viewer](https://github.com/Annabr04/glasses-free-3d-multi-viewer) — Research and software-scaffold foundation for multi-viewer autostereoscopic (glasses-free 3D) systems.

## What I work with

Kotlin, Python, C++17, Java, SQL, JavaScript. Jetpack Compose, FastAPI, SQLAlchemy, SQLite, CMake, Docker, Git, GitHub Actions, JUnit, pytest, Postman/Newman.

## Contact

[AnnaBrackat@gmail.com](mailto:AnnaBrackat@gmail.com) · [LinkedIn](https://www.linkedin.com/in/anna-brackat-a82832229/) · [github.com/Annabr04](https://github.com/Annabr04) · Manchester, NH
