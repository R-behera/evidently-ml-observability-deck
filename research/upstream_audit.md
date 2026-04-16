# Upstream audit

        - Paper anchor: Evidently
        - Upstream repo: https://github.com/evidentlyai/evidently
        - Local clone: /Users/Rb/Documents/LLM based projects /sources/evidentlyai__evidently
        - Branch: main
        - Commit: eb5d82a4d423e4244de63f5ed5f5d63d0651c2ef
        - File count scanned: 1237
        - Text files scanned: 1152

        ## Strengths

        - Repository has a top-level README.
- Repository appears to include a test surface.
- Repository has GitHub Actions or another CI entry point.

        ## Findings

        - No dedicated docs directory detected for architecture or operations guidance.
- No container packaging signal detected, which makes demos and deployment less portable.
- Mixed filename conventions detected: PascalCase, kebab-case, snake_case.
- Open maintenance markers detected: FIXME in 1 file(s), TODO in 17 file(s), XXX in 1 file(s).
- Large files that may benefit from decomposition: ui/pnpm-lock.yaml (6177 lines), src/evidently/core/metric_types.py (1901 lines), src/evidently/legacy/tests/data_quality_tests.py (1776 lines).

        ## Dominant file types

        - `.py`: 804
- `.tsx`: 242
- `.ipynb`: 25
- `.ts`: 19
- `<none>`: 18
- `.json`: 16
- `.md`: 15
- `.yml`: 13

        ## Maintenance markers

        - TODO: src/evidently/core/serialization.py, src/evidently/legacy/metric_results.py, src/evidently/cli/ui.py, src/evidently/cli/demo_project.py, src/evidently/presets/drift.py, src/evidently/legacy/utils/data_preprocessing.py, src/evidently/legacy/calculations/data_drift.py, src/evidently/legacy/calculations/data_quality.py
- FIXME: src/evidently/legacy/collector/app.py
- XXX: ui/pnpm-lock.yaml
