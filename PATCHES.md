# Local fixes on top of upstream LLM Vision

This fork (branch `tvofi`) is upstream LLM Vision plus the fixes below. Releases are named
`<upstream tag>-tvofi.<n>` and installed through HACS as a custom repository.

1. **Sonnet 5.x thinking** (`providers.py`, `Anthropic._apply_parameters`): with a thinking budget of 0,
   Claude Sonnet 5.x rejects `{"type": "disabled"}` and expects `{"type": "between_tools"}`.
2. **Anthropic key check** (`providers.py`, `Anthropic.validate`): the test request sent
   `temperature: 0.5`, which Claude 5 models reject, so valid keys were reported as invalid.

`.tvofi-base` records the upstream release the fixes sit on. The workflow
`.github/workflows/upstream-update.yml` checks weekly for a newer upstream release, replays the fixes on
top of it and opens a pull request, or an issue if they conflict.
