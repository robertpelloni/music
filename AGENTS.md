# AGENTS.md

## Skills (progressive disclosure — full text loads only when a task matches)

- **suno-download-verification-manifest** — Verify a local Suno download library against suno.com: resolve every track ID with zero not-found, classify cover attribution and titles of record, score rows into strict vs pattern-level evidence tiers in a CSV manifest, and apply the pattern tier only on Robert’s ruling, flipping the usable flag in both the manifest and the downstream credits file. Full text: HyperNexus /api/skills/read?name=suno-download-verification-manifest (storage: skill-mining library, projects/music/suno-download-verification-manifest/)
