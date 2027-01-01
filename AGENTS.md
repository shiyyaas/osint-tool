# Agent instructions

## Research policy (required)

Before starting any research task, read [CORE.md](CORE.md) for the project's scope. Search the repository for related terms and read relevant studies, linked sources, documentation, code, and Git history. Check any research and evidence indexes that exist. If repository access is unavailable, disclose the limitation.

- If current work fully answers the question, summarize the findings and link the relevant files. Explain why further research was unnecessary.
- If evidence is missing, outdated, or disputed, or the owner requests deeper investigation, identify the gap and focus on it. Check existing open-source GitHub implementations, relevant research papers, datasets, and official documentation before proposing a new approach. Update the existing study when practical. Create a separate study for a distinct question and link it from any relevant indexes.
- Distinguish prior findings, newly verified evidence, proposed features, and measured project results. Cite sources and describe experiment conditions.
- For OSINT research, document the data sources and reuse terms, identifier types, connector versions, evidence provenance, evaluation datasets, ground truth, and relevant accuracy, coverage, false-positive, and performance metrics. Do not present published benchmarks as the project's own results.
- Distinguish observed evidence from inferred and analyst-confirmed relationships. Evaluate correlation and verification against explicit ground truth using synthetic or consented cases.
- After completing each research task, commit useful findings and supporting notes to the repository alongside the study. Only when they add genuine clarity or analytical value, also generate and commit supporting visuals and data such as sample images, graphs, diagrams, tables, or datasets. Store these assets in `docs/research/assets/<study>/` and embed or link them in the study with explanatory captions.
- Cite each source and record reuse terms. If redistribution is restricted or unclear, link to the original and summarize the relevant information. For original graphs, include shareable data or calculations and clearly label illustrative examples.
- Remove credentials, unnecessary personal information, sensitive case evidence, and confidential data from files and embedded metadata before committing.

Apply this policy across the project, including OSINT tool integration, public-source collection, evidence normalization, correlation, verification, relationship graphs, reporting, web interface design, backend architecture, and deployment.

## Remote builds and releases (required)

Run all official project builds, automated build validation, research builds, and releases remotely through GitHub Actions. Do not compile or package the project on the owner's laptop.

- Use the local checkout for editing, design review, and Git operations. Commit and push changes to GitHub, then trigger or monitor the relevant workflow.
- When a component needs a new build or test target, add or extend a workflow and choose a runner suited to that target. Apply this rule to future implementation plans.
- Check workflow results and logs before reporting success. Fix failures in the source or workflow, push the correction, and rerun remotely.
- Use workflow artifacts for development and research testing. Report CI results separately from connector reliability, evidence verification accuracy, correlation accuracy, and live-source performance. Use synthetic or explicitly consented fixtures for investigation tests.
- Keep credentials, private datasets, sensitive case evidence, and confidential information out of public artifacts and logs. Publish a release only when the owner requests one.

## Documentation and GitHub delivery (required)

- Format all research reports, design specifications, plans, and decision documents for comfortable reading in GitHub's rendered Markdown. Use descriptive headings, short paragraphs, clear lists, compact comparison tables, and a linked contents or section index when a document is long.
- Give complex screens, workflows, experiments, and findings their own subsections instead of cramming essential details into very wide tables. Include sources, limitations, and clear distinctions between verified findings and proposals.
- Keep the central research index current and link related documents. Check Markdown structure, internal links, and source references before reporting completion.
- Commit and push every completed, relevant project artifact, including research notes, plans, design documentation, supporting evidence, and code, to GitHub. Do not leave requested deliverables only in chat or local files. Do not commit credentials, private student information, unlicensed assets, or unrelated files.
