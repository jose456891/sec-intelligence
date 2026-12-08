# SEC Intelligence

SEC Intelligence is a Python, Flask and MariaDB research application by **Jose Garcia Torres**, connecting SEC filings, company records and evidence-linked AI analysis.

## Get the source

**[Buy a nonexclusive source-code license — $3,000 USD](https://sec.lionpridefinancial.com/project)**

One payment per buyer covers the supplied source release for use, modification and deployment by the buyer or their organization. Checkout and delivery are handled on the project website. Review the [license terms](https://sec.lionpridefinancial.com/project/license) before purchasing.

The full implementation is held in a private repository. This public scaffold contains the directory layout, architecture descriptions and links to the application and demo. The licensed release includes application code, tests, documentation and the optional inference service. Buyers provide their own hosting, credentials, data and model weights.

## Explore the project

- **[Research platform](https://sec.lionpridefinancial.com/)** — browse research data free after a bot check.
- **[Technical white paper](https://sec.lionpridefinancial.com/engineering)** — architecture, validation, lineage and operations.
- **[Interactive validation demo](https://sec.lionpridefinancial.com/demo)** — replay 12 saved SEC classifications through quotation and consistency checks.
- **[Source-code license](https://sec.lionpridefinancial.com/project)** — purchase the supplied release for a one-time $3,000.

Public visitors can inspect saved analysis. Submitting new AI prompts requires separate authorization. A source purchase grants the rights described in the license; hosted AI and administrative access are managed separately.

## Architecture

```mermaid
flowchart LR
    SEC[SEC disclosures] --> Ingest[Python ingestion]
    Ingest --> DB[(MariaDB)]
    Ingest --> Evidence[Document paragraphs and evidence]
    Evidence --> Model[Private model service]
    Model --> Validate[Quotation and consistency checks]
    Validate --> DB
    DB --> Web[Flask research views]
```

The application supports metadata ingestion, document processing, candidate detection, bounded evidence retrieval, model orchestration and saved analytical results. Validation checks connect quotations to source text and reject inconsistent result fields. Retries preserve an unknown result when inference is unavailable.

The deployed web application, database and workers are hosted on IONOS. The optional model service runs separately on a GPU host. Saved results and the public demo illustrate the workflow; they are not an accuracy benchmark.

## Scaffold layout

```text
sec-intelligence/
├── README.md
├── project.json
├── index.html                 # Redirects to the purchase page when hosted
├── sec_forms_search/
│   ├── db/README.md            # Storage responsibilities
│   ├── ingest/README.md        # SEC integration responsibilities
│   ├── semantic/README.md      # AI workflow responsibilities
│   └── templates/README.md     # Web interface responsibilities
├── inference/README.md         # Optional model-service responsibilities
├── schemas/README.md           # Validation-contract overview
├── tests/README.md             # Testing overview
└── deploy/README.md            # Deployment overview
```

The folders contain documentation placeholders. Obtain the runnable application through the [source-code offer](https://sec.lionpridefinancial.com/project). The [deployed JSON inventory](https://sec.lionpridefinancial.com/engineering/project-tree.json) describes the authoritative IONOS source files using metadata only.

## Author

**Jose Garcia Torres** — Python, SQL, AI applications, analytics and workflow automation.

[Professional profile](https://sec.lionpridefinancial.com/engineering/resume) · [LinkedIn](https://www.linkedin.com/in/jose-garcia-torres-405ba584) · [Schedule a project walkthrough](https://calendly.com/jgarcia-29/30min)
