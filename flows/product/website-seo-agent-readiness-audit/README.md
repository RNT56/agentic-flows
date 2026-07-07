# Website SEO and agent-readiness audit

Run an evidence-backed SEO and agent-readiness audit for a live website, producing validated findings, scores, benchmarks, and approval-gated remediation guidance.

This flow wraps the implementation contract from `RNT56/SEO-workflow` without copying the SEO implementation into this catalog. `agentic-flows` owns the portable workflow shape: typed inputs and outputs, node instructions, evidence artifacts, quality gates, and approval boundaries. `SEO-workflow` owns the concrete scanner, renderer evidence, findings, score, benchmark, remediation plan, report bundle, MCP/API/Agent Skills discovery, and validation commands.

The core shape is intake -> plan -> scan -> lint -> benchmark -> handoff -> risk classify -> approval -> close out. Its live crawl and report-contract gates are `external-production` because a completed standalone run would fabricate a real website crawl. It is honest only on a runtime wired to the public web and the SEO polish CLI.

Use this flow when the desired outcome is a reusable audit/remediation contract for a website, not a one-off note. The default command is `pnpm dlx @seo-polish/cli seo-polish`; consumers can override `seo_polish_command` with a local checkout command such as `pnpm --filter @seo-polish/cli seo-polish`.

Source repository access is optional for URL-only audit work. It becomes required before claiming source-backed remediation or applying `patch.diff`. Sensitive decisions remain approval-gated: indexing, canonical strategy, auth, payment, crawler policy, AI policy, mutating MCP behavior, product prices, local business data, private URLs, and any source change without clear validation commands.

This flow is **contract-first**: the `flow.yaml`, README, and sample are authored and validate today, but no completed run bundle ships, because a completed standalone run would fabricate public-web crawl evidence and reviewer approval. Supported consumers: thinclaw, nilcore, crustcore.

## Maturity rubric

| Area | Status | Evidence |
| --- | --- | --- |
| Schema validity | Ready | `flowctl validate` covers graph, contract outputs, command-backed tool nodes, and required gate evidence refs. |
| Sample contract | Ready | `examples/samples/product/website-seo-agent-readiness-audit.sample.json` covers required inputs and expected outputs. |
| Implementation binding | Ready | Tool nodes map to `seo-polish scan`, `seo-polish report lint`, `seo-polish benchmark`, and `seo-polish plan build`. |
| Run evidence | Open | A completed run needs a runtime wired to a real public website and the SEO polish CLI; a standalone run would fabricate that state, so none ships. |
| Optional consumers | Target | Designed for nilcore command/browser execution, thinclaw approval routing, and crustcore verifier-owned gate evidence; not yet proven by adapter smoke evidence. |
| Promotion gate | Open | Needs a real external-production run bundle plus adapter evidence before `preview` or `stable`. |
