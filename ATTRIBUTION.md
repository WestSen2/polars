# Attribution

## K-Dense skill content

This standalone Kimi plugin incorporates the `polars` skill from Scientific Agent Skills.

- Upstream repository: https://github.com/K-Dense-AI/scientific-agent-skills
- Upstream directory: `skills/polars`
- Exact source commit: `4c84072e38c381581b8217a314211d24cc20a4d3`
- Commit-specific source: https://github.com/K-Dense-AI/scientific-agent-skills/tree/4c84072e38c381581b8217a314211d24cc20a4d3/skills/polars
- Skill content copyright: Copyright (c) 2025 K-Dense Inc.
- Skill content license: MIT. The complete license text is included in `LICENSE`.

Standalone Kimi packaging and porting changes are by WestSen2. The port removes host-specific tool restrictions and installation commands, while retaining the Polars lazy/streaming, validation, and pandas migration guidance.

## Underlying Polars library

Polars is a separate project available at https://github.com/pola-rs/polars and is licensed under the MIT License. Its license applies to the Polars dependency, not as a replacement for the K-Dense copyright and license notice above.

No Polars source code, binary, or dependency package is vendored in this plugin. Users must obtain and install Polars separately under its own license.
