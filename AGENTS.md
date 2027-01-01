# ShelfSense agent instructions

## Research policy (required)

Before starting any research task, read [CORE.md](CORE.md) for ShelfSense's project scope. Search the repository for related terms and read relevant studies, linked sources, documentation, code, and Git history. Check any research and evidence indexes that exist. If repository access is unavailable, disclose the limitation.

- If current work fully answers the question, summarize the findings and link the relevant files. Explain why further research was unnecessary.
- If evidence is missing, outdated, or disputed, or the owner requests deeper investigation, identify the gap and focus on it. Check existing open-source GitHub implementations, relevant research papers, datasets, and official documentation before proposing a new approach. Update the existing study when practical. Create a separate study for a distinct question and link it from any relevant indexes.
- Distinguish prior findings, newly verified evidence, proposed features, and measured ShelfSense results. Cite sources and describe experiment conditions.
- For computer vision research, document the dataset and license, product classes, shelf conditions, lighting, occlusion, camera angle, model version, test split, and relevant detection, counting, and inference metrics. Do not present published benchmarks as ShelfSense's own results.
- Distinguish visible on-shelf product counts from actual store inventory. Evaluate empty-space detection and misplaced-product detection against explicit shelf layout or planogram ground truth.
- After completing each research task, commit useful findings and supporting notes to the repository alongside the study. Only when they add genuine clarity or analytical value, also generate and commit supporting visuals and data such as sample images, graphs, diagrams, tables, or datasets. Store these assets in `docs/research/assets/<study>/` and embed or link them in the study with explanatory captions.
- Cite each source and record reuse terms. If redistribution is restricted or unclear, link to the original and summarize the relevant information. For original graphs, include shareable data or calculations and clearly label illustrative examples.
- Remove credentials, identifiable customer or employee footage, and confidential retailer data from files and embedded metadata before committing.

Apply this policy across ShelfSense, including object detection, YOLO model selection, shelf datasets, product counting, shelf arrangement analysis, inventory insights, notifications, web dashboard design, backend architecture, and deployment.

## Remote builds and releases (required)

Run all official ShelfSense builds, automated build validation, research builds, and releases remotely through GitHub Actions. Do not compile or package ShelfSense on the owner's laptop.

- Use the local checkout for editing, design review, and Git operations. Commit and push changes to GitHub, then trigger or monitor the relevant workflow.
- When a component needs a new build or test target, add or extend a workflow and choose a runner suited to that target. Apply this rule to future implementation plans.
- Check workflow results and logs before reporting success. Fix failures in the source or workflow, push the correction, and rerun remotely.
- Use workflow artifacts for development and research testing. Report CI results separately from real-image detection accuracy, counting accuracy, inference performance, and notification delivery tests. Use test recipients for simulated alerts.
- Keep credentials, private datasets, sensitive retail imagery, and confidential store information out of public artifacts and logs. Publish a release only when the owner requests one.
