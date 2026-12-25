# Career-Ops · From a job description to an application decision

One row in a tracker can tell you that a role scored 4.2 out of 5. The more useful record is the reasoning behind it. Which requirements can the candidate demonstrate? Which skills are adjacent? What still needs to be verified before the application goes out?

This is a personal working fork of [Career-Ops](https://github.com/career-ops-hq/career-ops), created by **Santiago Fernández de Valderrama**. The fork applies the upstream software to a job search, with candidate materials, evaluation reports and a review queue. The [sample report](examples/sample-report.md) illustrates the workflow using a fictional employer.

[Setup](docs/SETUP.md) · [Architecture](docs/ARCHITECTURE.md) · [Customization](docs/CUSTOMIZATION.md) · [Español](README.es.md) · [Upstream demo](docs/demo.gif)

## Follow one application

In the sample report, Acme AI asks for production experience with language models. The candidate has built model monitoring infrastructure and an LLM evaluation toolkit. The report identifies what each project demonstrates and flags a gap in direct experience. That gap gives the applicant a specific question to address in the interview plan.

```mermaid
flowchart TD
    A["Role description"] --> C["Match requirements to evidence"]
    B["CV, profile and project examples"] --> C
    C --> D["Write the evaluation and identify gaps"]
    D --> E["Prepare a tailored PDF"]
    D --> F["Stage a tracker entry"]
    F --> G["Merge and check the tracker"]
    G --> H["Review in the terminal dashboard"]
    E --> I["Applicant reviews the materials and decides"]
    H --> I
```

The [evaluation instructions](modes/oferta.md) organize the report into six sections, covering the role, experience match, seniority, compensation, CV changes and interview preparation. The [PDF generator](generate-pdf.mjs) uses Playwright and an [HTML template](templates/cv-template.html). A score is a prompt for review. Check every claim in the draft against the source CV before sending anything.

## What happens when two workers find the same role?

The [batch runner](batch/batch-runner.sh) gives workers separate jobs. Each worker can stage a tab-separated file instead of editing the tracker concurrently. The [merge script](merge-tracker.mjs) compares incoming rows with existing records, including a normalized company name and a fuzzy match on the role.

Suppose a role already marked **Interview** receives a higher score during a second evaluation. The merge can update the score and report link while preserving the existing application status. A lower-scoring duplicate is skipped. The [verification script](verify-pipeline.mjs) checks for issues such as missing reports, malformed rows and unmerged entries.

| To inspect | Open |
| --- | --- |
| Which files belong to the applicant and which define the system | [Data contract](DATA_CONTRACT.md) |
| How roles are discovered and evaluated | [Portal examples](templates/portals.example.yml), [scanner](modes/scan.md) and [shared criteria](modes/_shared.md) |
| How a Markdown tracker becomes a terminal interface | [Go data parser](dashboard/internal/data/career.go) and [Bubble Tea dashboard](dashboard/main.go) |
| How the same workflow supports different career paths | [Example CV](examples/cv-example.md) and [dual-track profile](examples/dual-track-engineer-instructor/) |

## Try the tools with sample data

Use a private working copy. This fork contains candidate-specific files, so start with the [example profile](config/profile.example.yml) and a fictional CV when experimenting. Review the information a configured agent may send to its model provider. The [data contract](DATA_CONTRACT.md) describes update behavior and does not guarantee that files are excluded from Git.

With Node.js 18 or later, run these commands from the project root. Chromium is used for PDF generation.

```sh
npm install
npx playwright install chromium
npm run doctor
```

The setup check identifies missing local configuration. Follow the [setup guide](docs/SETUP.md) to prepare your own profile and CV. The [Claude Code skill](.claude/skills/career-ops/SKILL.md), [OpenCode commands](.opencode/commands/) and [Codex guide](docs/CODEX.md) describe the available interfaces.

With a local application tracker in place, preview a merge and check its inputs using `npm run merge -- --dry-run` and `npm run verify`. For the optional dashboard, use the Go version specified in [go.mod](dashboard/go.mod).

```sh
cd dashboard
go build -o career-dashboard .
./career-dashboard --path ..
```

## Credits and responsible use

The [original case study](https://santifer.io/career-ops-system) describes Santiago’s personal outcomes. See his [portfolio](https://santifer.io), [related website project](https://github.com/santifer/cv-santiago), [community](https://discord.gg/8pRpHETxa4) and [support link](https://buymeacoffee.com/santifer).

Keep the applicant in control of submissions. Review generated material for accuracy and follow each employment site’s terms. The software offers no guarantee of a hiring outcome. Read the [full disclaimer](LEGAL_DISCLAIMER.md), [citation metadata](CITATION.cff) and [contribution guidelines](CONTRIBUTING.md).

Copyright © 2026 Santiago Fernández de Valderrama. Distributed under the [MIT License](LICENSE).
