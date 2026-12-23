**[Home](Home)** · [Maintenance](Maintenance) · [Standards](Standards)

## Guides

### Delivery
- [Delivery graph](Delivery-graph)
- [Versioning](Versioning)
- [Dev releases](Dev-releases)
- [Kings Actions Bot](Kings-Actions-Bot)

### Testing
- [Dependency review](Dependency-review)
- [UI snapshot tests](UI-snapshot-tests)

### By repository type
- [Script repositories](Script-repositories)
- [Docs repositories](Docs-repositories)
- [Python modules](Python-modules)
- [Claude Code plugins](Claude-Code-plugins)

## Reusable workflows

### CI
- [scripts-pipeline](Workflow-scripts-pipeline)
- [scripts-ci](Workflow-scripts-ci) (superseded)
- [python-module-ci](Workflow-python-module-ci)
- [pyqt-app-ci](Workflow-pyqt-app-ci)
- [plugin-pipeline](Workflow-plugin-pipeline)
- [plugin-ci](Workflow-plugin-ci) (superseded)
- [plugin-eval](Workflow-plugin-eval)
- [python-quality](Workflow-python-quality)
- [workflow-audit](Workflow-workflow-audit)
- [dev-dependency-check](Workflow-dev-dependency-check)
- [docs-ci](Workflow-docs-ci)
- [docs-eval](Workflow-docs-eval)

### UI snapshots
- [ui-snapshot](Workflow-ui-snapshot)
- [ui-snapshot-accept](Workflow-ui-snapshot-accept)

### Release
- [python-module-release](Workflow-python-module-release)
- [plugin-release](Workflow-plugin-release)
- [publish-release](Workflow-publish-release)
- [pr-release](Workflow-pr-release)

### Dev release
- [python-module-dev-release](Workflow-python-module-dev-release)
- [app-dev-release](Workflow-app-dev-release)
- [app-snapshot](Workflow-app-snapshot) (alias)

### Build and distribution
- [app-distribution](Workflow-app-distribution)
- [installer-check](Workflow-installer-check)

### Pull requests
- [pr-title](Workflow-pr-title)
- [pr-title-recheck](Workflow-pr-title-recheck)
- [evidence-check](Workflow-evidence-check)
- [actions-flow-diff](Workflow-actions-flow-diff)
- [self-update](Workflow-self-update)

### Wiki
- [wiki-sync](Workflow-wiki-sync)

### Static sites
- [site-build](Workflow-site-build)
- [site-publish](Workflow-site-publish)

## Actions

### Unit tests
- [Bash (shell-unit-test)](Actions-scripts#shell-unit-test)
- [Node (node-unit-test)](Actions-scripts#node-unit-test)
- [Python (python-unit-test)](Actions-python#python-unit-test)
- [Optional pytest](Actions-pyqt#optional-pytest)

### Code checks
- [Shell lint and text guard](Actions-scripts)
- [python-check](Actions-python#python-check)
- [python-lock](Action-python-lock)
- [import-all](Actions-pyqt#import-all)
- [pyqt-app-ci](Actions-pyqt#pyqt-app-ci)
- [assets-check](Action-assets-check)
- [actionlint](Action-actionlint)
- [python-ruff-lint](Action-python-ruff-lint)
- [openapi-lint](Action-openapi-lint)
- [openapi-compatibility](Action-openapi-compatibility)
- [coverage-gate](Action-coverage-gate)
- [python-ruff-imports / python-ruff-format](Action-python-ruff-fix)
- [zizmor](Action-zizmor)
- [gitleaks](Action-gitleaks)
- [dev-dependency-check](Action-dev-dependency-check)
- [docs-ci-config](Action-docs-ci-config)
- [docs-eval](Action-docs-eval)
- [artifact-link](Action-artifact-link)
- [ci-self-update](Action-ci-self-update)
- [gitflow-sync-open](Action-gitflow-sync-open)
- [gitflow-sync-merge](Action-gitflow-sync-merge)

### UI snapshots
- [snapshot-report](Actions-ui-snapshot#snapshot-report)
- [snapshot-commit](Actions-ui-snapshot#snapshot-commit)

### Versioning and release
- [pr-title-check](Action-pr-title-check)
- [pr-title-recheck](Action-pr-title-recheck)
- [version-bump](Action-version-bump)
- [check-version](Action-check-version)
- [dev-version](Action-dev-version)
- [dev-release-notes](Action-dev-release-notes)
- [app-ci-inputs](Action-app-ci-inputs)
- [snapshot-version](Action-snapshot-version) (alias)
- [releases-file](Action-releases-file)

### Build
- [python-package-build](Actions-python#python-package-build)
- [app-build](Action-app-build)
- [inno-setup](Action-inno-setup)
- [installer-test](Action-installer-test)
- [installer-previous](Action-installer-previous)
- [nuitka](Action-nuitka)
- [release-manifest](Action-release-manifest)
- [build](Action-build)
- [to-zip](Action-to-zip)

### Git and the bot
- [git/* (bot-token, commit-bot, tags, releases…)](Action-git)

### Code standardization
- [python-isort-imports](Action-python-isort-imports)
- [graphify-update](Action-graphify-update)

### Pull requests
- [evidence-check](Action-evidence-check)
- [jobs-result](Action-jobs-result)
- [job-rerun](Action-job-rerun)

### Wiki
- [wiki-merge](Action-wiki-merge)
- [wiki-checkout](Action-wiki-checkout)
- [wiki-wait](Action-wiki-wait)

### Static sites
- [site-build](Action-site-build)
- [site-publish](Action-site-publish)
- [pages-check](Action-pages-check)

### Claude Code plugins
- [Plugin actions](Actions-plugins)
