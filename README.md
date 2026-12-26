# Power BI Code

I use Git to review Power BI changes, automate model documentation and check reports built with AI. Here are the tools and examples I share with other developers.

| What do you want to do? | Start here | Example result |
| --- | --- | --- |
| Review a pull request | [PBIP change summary](.github/automation.md) | A reviewer can see that a measure changed on the Sales page. |
| Document a model | [Metadata installer](scripts/pbip-metadata-installer/) | A Markdown inventory of model tables and measures. |
| Build and check a report | [Report Builder](skills/powerbi-report-builder/) | A report page and a screenshot to review. |
| Reuse an existing design | [Theme Style](skills/power-bi-theme-style/) | A theme JSON file with a reusable color palette. |

[Five worked examples](examples/) · [How I built a report with Claude](https://odetma.github.io/report-with-claude.html?utm_source=github&utm_medium=referral&utm_campaign=github_to_site&utm_content=powerbi_readme) · [All guides](https://odetma.github.io/?utm_source=github&utm_medium=referral&utm_campaign=github_to_site&utm_content=code_home)

## What's Inside

| Area | Folder | Use it for |
| --- | --- | --- |
| DAX functions | [`dax/`](dax/) | Reusable DAX query functions, especially time-intelligence helpers. |
| TMDL examples | [`tmdl/`](tmdl/) | Date table definitions, model functions, and HTML-measure examples. |
| Metadata installer | [`scripts/pbip-metadata-installer/`](scripts/pbip-metadata-installer/) | Install automatic PBIP Markdown documentation, with optional Power BI Service links. |
| Scripts | [`scripts/`](scripts/) | Tabular Editor and automation scripts for Power BI development workflows. |
| Prompts | [`prompts/`](prompts/) | Prompt templates for Power BI QA, report review, and AI-assisted workflows. |
| Theme skill | [`skills/power-bi-theme-style/`](skills/power-bi-theme-style/) | Instructions and starter assets for extracting PBIP styling and creating Power BI theme presets. |
| Report Builder skill | [`skills/powerbi-report-builder/`](skills/powerbi-report-builder/) | Model-aware PBIR authoring, drillthrough, validation, Desktop reload, and saved screenshot review, including opt-in native UIA warning handling. |
| PBIP change summary | [`.github/workflows/pbip-summary.yml`](.github/workflows/pbip-summary.yml) | GitHub Actions workflow that summarizes PBIP/TMDL/report changes in pull requests. |

## Quick Start

1. Browse the folder that matches your use case.
2. Read the folder-level `README.md` for usage notes.
3. Copy the relevant snippet into your Power BI model, Tabular Editor script, PBIP project, or AI workflow.
4. Replace sample table, column, path, and measure names with your own model names.

### Build reports with an AI assistant

The [Power BI Report Builder skill](skills/powerbi-report-builder/README.md) is a portable, Windows-based workflow for Codex, Claude Code, and compatible local skill clients. It supports opening `definition.pbir` directly, so a generated PBIP launcher is not required.

From a clone of this repository:

```powershell
.\scripts\install-powerbi-report-builder.ps1
# Follow the printed setup command for your installed skill folder.
```

Install Power BI Desktop 2.159+, Python 3.10+, Node.js 20+ with npm, and Git first. Then run the installed skill's `scripts/setup.ps1`, configure Microsoft's modeling MCP in your AI client, and open your report in Desktop. Setup installs pinned dependencies locally; it does not change your global PATH or configure authentication.

Ask your assistant to use `$powerbi-report-builder` and provide the report path and desired change. Its workflow is **inspect → author → validate → reload → capture → review → save**. Native confirmation of the exact multiple-source warning is off by default and requires your authorization. See the [installation and usage guide](skills/powerbi-report-builder/README.md) for client-specific destinations, commands, limitations, and tested versions.

### Install automatic report documentation

The [PBIP Metadata Documentation Installer](scripts/pbip-metadata-installer/README.md) creates a portable documentation pipeline in an existing PBIP repository. It preserves multiline DAX/M and descriptions, supports Unicode names, and optionally enriches documents with Power BI workspace links.

```powershell
.\scripts\pbip-metadata-installer\install.ps1 -RepositoryPath "C:\Repos\MyPowerBI" -WhatIf
# Remove -WhatIf to install. Add -WithService for optional service enrichment.
```

Requires Python 3.11+ and Git. Installation does not commit, push or change cloud permissions. The package includes English setup instructions, offline regression/integration tests, a standalone ZIP builder, and no preconfigured operational IDs or credentials.

## Repository Map

```text
.
├── dax/
│   └── time-intelligence/
├── tmdl/
│   ├── date-table/
│   └── html-measures/
├── scripts/
│   └── tabular-editor/
├── prompts/
├── skills/
│   ├── power-bi-theme-style/
│   └── powerbi-report-builder/
└── .github/
    ├── scripts/
    └── workflows/
```

## Highlights

- Safe same-period-last-year DAX logic for incomplete periods and leap years.
- A reusable TMDL date table.
- HTML-based Power BI measures for advanced table/dashboard layouts.
- A Tabular Editor C# script for exporting model metadata.
- A PBIP pull-request summary workflow for reviewers.
- Theme extraction and style preset resources for Power BI custom themes.
- A portable PBIR Report Builder skill with local setup, native Desktop dialog handling, saved screenshot review, and tested product/month drillthrough guidance.

## Requirements

Most snippets can be used independently. Depending on the file, you may need:

- Power BI Desktop.
- Tabular Editor 2 or 3 for C# scripts and TMDL workflows.
- A PBIP project if using the PBIP change summary workflow.
- GitHub Actions enabled if copying the workflow into another repository.
- Windows, Desktop Bridge-compatible Power BI Desktop, Node, Python, and a configured modeling MCP for the Report Builder skill; see its README for exact requirements.

## Notes

- Treat these files as starting points. Validate all code against your own model structure before using it in production.
- Some examples use specific sample table names such as `DIM_DATE`, `DW_DIM_DATE_VW`, `FactSales`, or `DimProduct`. Rename them to match your model.
- HTML measures can be powerful, but they should be tested carefully for performance and rendering behavior in your report environment.

## Contributing

Issues and pull requests are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for guidelines.

## License

This repository is available under the MIT License. See [`LICENSE`](LICENSE).
