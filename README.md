# Hi, I'm Saina

I'm a CS student building security and privacy tooling in Python. I like
problems where the failure mode is the interesting part: a secret scanner
that must not leak the secrets it finds, a crisis detector that must not
say "no risk" while it is down, a parser that must not trust its input.

## Security and privacy projects

- [mcpscan](https://github.com/sainakakkar2006/mcpscan): security scanner
  for MCP servers and AI-agent tool configurations. Detects tool poisoning,
  over-broad scopes, and exfiltration paths, with a deterministic risk score
  built for CI.
- [pii-secret-scanner](https://github.com/sainakakkar2006/pii-secret-scanner):
  DevSecOps CLI that catches leaked credentials before they reach a public
  repo. Masks every value it prints, because a scanner that echoes secrets
  into CI logs becomes a leak vector itself.
- [access-audit-api](https://github.com/sainakakkar2006/access-audit-api):
  SSH auth log analysis as a CLI and a FastAPI service. Flags brute-force
  and credential-spraying patterns with deterministic, diffable reports.
- [harbor](https://github.com/sainakakkar2006/harbor): crisis-safety and
  SB 243 compliance API for AI chat apps. Privacy by design: the audit log
  stores salted hashes and metadata, never message content.

## AI systems

- [researchpilot](https://github.com/sainakakkar2006/researchpilot):
  multi-agent research system on Gemini that adversarially fact-checks its
  own answers and scores groundedness in code, not in the prompt.
- [immigration-copilot](https://github.com/sainakakkar2006/immigration-copilot):
  free tool for immigrant families that decodes USCIS letters and tracks
  deadlines, in 12 languages.
  [Live app](https://immigration-copilot-adazqhaecrqc8g7dujpe7h.streamlit.app/).

## How I think about this work

Security tools get held to a higher standard than normal software, so in my
projects the edge cases and failure modes are the tested part: exit codes,
masking, fail-closed behavior, and inputs that lie. Everything above has a
test suite and CI.

Reach me at kakkarsaina0@gmail.com.
