---
acting_count: 80
action_class_counts:
  acting: 80
  connected: 222
api_specs:
- filename: imagiolabs-com-agent-authority-api-openapi.yml
  format: yaml
  label: Imagio Labs Agent Authority API
  slug: imagiolabs-com-agent-authority-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-agent-authority-api-openapi.yml
- filename: imagiolabs-com-agent-ops-api-openapi.yml
  format: yaml
  label: Imagio Labs Agent Ops API
  slug: imagiolabs-com-agent-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-agent-ops-api-openapi.yml
- filename: imagiolabs-com-agent-trust-api-openapi.yml
  format: yaml
  label: Imagio Labs Agent Trust API
  slug: imagiolabs-com-agent-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-agent-trust-api-openapi.yml
- filename: imagiolabs-com-content-docs-api-openapi.yml
  format: yaml
  label: Imagio Labs Content Docs API
  slug: imagiolabs-com-content-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-content-docs-api-openapi.yml
- filename: imagiolabs-com-defi-signals-api-openapi.yml
  format: yaml
  label: Imagio Labs Defi Signals API
  slug: imagiolabs-com-defi-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-defi-signals-api-openapi.yml
- filename: imagiolabs-com-free-preview-api-openapi.yml
  format: yaml
  label: Imagio Labs Free Preview API
  slug: imagiolabs-com-free-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-free-preview-api-openapi.yml
- filename: imagiolabs-com-gpu-price-intelligence-api-openapi.yml
  format: yaml
  label: Imagio Labs Gpu Price Intelligence API
  slug: imagiolabs-com-gpu-price-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-gpu-price-intelligence-api-openapi.yml
- filename: imagiolabs-com-inference-api-openapi.yml
  format: yaml
  label: Imagio Labs Inference API
  slug: imagiolabs-com-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-inference-api-openapi.yml
- filename: imagiolabs-com-market-data-api-openapi.yml
  format: yaml
  label: Imagio Labs Market Data API
  slug: imagiolabs-com-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-market-data-api-openapi.yml
- filename: imagiolabs-com-mcp-api-openapi.yml
  format: yaml
  label: Imagio Labs MCP API
  slug: imagiolabs-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-mcp-api-openapi.yml
- filename: imagiolabs-com-quantum-compute-api-openapi.yml
  format: yaml
  label: Imagio Labs Quantum Compute API
  slug: imagiolabs-com-quantum-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-quantum-compute-api-openapi.yml
- filename: imagiolabs-com-quantum-safety-api-openapi.yml
  format: yaml
  label: Imagio Labs Quantum Safety API
  slug: imagiolabs-com-quantum-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-quantum-safety-api-openapi.yml
- filename: imagiolabs-com-travel-ops-api-openapi.yml
  format: yaml
  label: Imagio Labs Travel Ops API
  slug: imagiolabs-com-travel-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-travel-ops-api-openapi.yml
- filename: imagiolabs-com-wallet-onchain-intel-api-openapi.yml
  format: yaml
  label: Imagio Labs Wallet Onchain Intel API
  slug: imagiolabs-com-wallet-onchain-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-wallet-onchain-intel-api-openapi.yml
- filename: imagiolabs-com-web-intelligence-api-openapi.yml
  format: yaml
  label: Imagio Labs Web Intelligence API
  slug: imagiolabs-com-web-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-web-intelligence-api-openapi.yml
- filename: imagiolabs-com-web-research-api-openapi.yml
  format: yaml
  label: Imagio Labs Web Research API
  slug: imagiolabs-com-web-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imagiolabs-com/openapi/imagiolabs-com-web-research-api-openapi.yml
consequence_counts:
  physical: 6
  read: 222
  safety-critical: 6
  write: 68
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Imagio Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /pqc/check
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /pqc/check
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /pqc/verify
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /pqc/verify
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /retry-budget
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /retry-budget
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /aegis/audit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /aegis/audit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /code-ship
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /code-ship
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /receipt-batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /receipt-batch
operation_count: 302
overview: 'Imagio Labs exposes 302 API operations that an AI agent could call, of which 80 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 222 read, 68 write, 6 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Imagio Labs
provider_slug: imagiolabs-com
slug: imagiolabs-com-agentic-access
source_filename: imagiolabs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/imagiolabs-com-openapi.json, openapi/relay_openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 302\n  by_action_class:\n    connected: 222\n    acting: 80\n  by_consequence:\n    read: 222\n    write: 68\n    safety-critical: 6\n    physical: 6\n  human_in_the_loop_required: 6\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market\n  method: get\n  operationId: market\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /watch\n  method: get\n  operationId: watch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /links\n  method: get\n  operationId: links\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weather\n  method: get\n  operationId: weather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gpu-quotes\n  method: get\n  operationId: gpu_quotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gpu-price-index\n  method: get\n  operationId: gpu_price_index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /compute-availability\n  method: get\n  operationId: compute_availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credit-pack\n  method: get\n  operationId: credit_pack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /injection-check\n  method: get\n  operationId: injection_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gh-user\n  method: get\n  operationId: gh_user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts\n  method: get\n  operationId: tts\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcribe\n  method: post\n  operationId: transcribe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /image-gen\n  method: get\n  operationId: image_gen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inference\n  method: get\n  operationId: inference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /macro-snapshot\n  method: get\n  operationId: macro_snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /macro-series\n  method: get\n  operationId: macro_series\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /macro-news\n  method: get\n  operationId: macro_news\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signal/verdict\n  method: get\n  operationId: signal_verdict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /research/brief\n  method: get\n  operationId: research_brief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trust/check\n  method: get\n  operationId: trust_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /wallet\n  method: get\n  operationId: wallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /summarize\n  method: get\n  operationId: summarize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /manifest-validate\n  method: get\n  operationId: manifest_validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decode-tx\n  method: get\n  operationId: decode_tx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /html-to-md\n  method: get\n  operationId: html_to_md\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /scrape\n  method: get\n  operationId: scrape\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /diff\n  method: get\n  operationId: diff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nl-sql\n  method: get\n  operationId: nl_sql\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /risk-grade\n  method: get\n  operationId: risk_grade\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit-claims\n  method: get\n  operationId: audit_claims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gas-forecast\n  method: get\n  operationId: gas_forecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-health\n  method: get\n  operationId: api_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /whale\n  method: get\n  operationId: whale\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalyst\n  method: get\n  operationId: catalyst\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compact\n  method: post\n  operationId: compact\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loop-check\n  method: post\n  operationId: loop_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map-schema\n  method: post\n  operationId: map_schema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /abi-gen\n  method: post\n  operationId: abi_gen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pr-docs\n  method: post\n  operationId: pr_docs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /localize\n  method: post\n  operationId: localize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prices\n  method: get\n  operationId: prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kpi\n  method: post\n  operationId: kpi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /state-token\n  method: post\n  operationId: state_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sentiment\n  method: get\n  operationId: sentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regcheck\n  method: post\n  operationId: regcheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receipt-verify\n  method: get\n  operationId: receipt_verify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /repo-sum\n  method: get\n  operationId: repo_sum\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pr-review\n  method: post\n  operationId: pr_review\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cron-webhook\n  method: post\n  operationId: cron_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp-shim\n  method: post\n  operationId: mcp_shim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rss-gate\n  method: get\n  operationId: rss_gate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp_discovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /seal\n  method: post\n  operationId: seal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open\n\
  \  method: post\n  operationId: open\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /base-telemetry\n  method: get\n  operationId: base_telemetry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /arb-scan\n  method: get\n  operationId: arb_scan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sec-parse\n  method: get\n  operationId: sec_parse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /npm-pulse\n  method: get\n  operationId: npm_pulse\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bridge-opt\n  method: get\n  operationId: bridge_opt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token-meter\n  method: post\n  operationId: token_meter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /retry-budget\n  method: post\n  operationId: retry_budget\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api-key-vault\n  method: post\n  operationId: api_key_vault\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-ingest\n  method: post\n  operationId: agent_ingest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /http-probe\n  method: get\n  operationId: http_probe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content-guard\n\
  \  method: get\n  operationId: content_guard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receipt-batch\n  method: post\n  operationId: receipt_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repo-gate\n  method: get\n  operationId: repo_gate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search-pack\n  method: get\n  operationId: search_pack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /wiki-pack\n  method: get\n  operationId: wiki_pack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social-x-ray\n  method: get\n  operationId: social_x_ray\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /manifest-lint\n  method: post\n  operationId: manifest_lint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kpi-charts\n  method: post\n  operationId: kpi_charts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outlink-retry\n  method: get\n  operationId: outlink_retry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /geo-gate\n  method: get\n  operationId: geo_gate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market-sent\n  method: get\n  operationId: market_sent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /earnings-calendar\n  method: get\n  operationId: earnings_calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insider-trades\n  method:\
  \ get\n  operationId: insider_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /short-interest\n  method: get\n  operationId: short_interest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /macro-calendar\n  method: get\n  operationId: macro_calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /options-iv\n  method: get\n  operationId: options_iv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyst-ratings\n  method: get\n  operationId: analyst_ratings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /13f-holdings\n  method: get\n  operationId: 13f_holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dividend-calendar\n  method: get\n  operationId: dividend_calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding-rates\n  method: get\n  operationId: funding_rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /liquidations\n  method: get\n  operationId: liquidations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token-unlocks\n  method: get\n  operationId: token_unlocks\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /defi-tvl\n  method: get\n  operationId: defi_tvl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dex-volume\n  method: get\n  operationId: dex_volume\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /onchain-whale-flow\n  method: get\n  operationId: onchain_whale_flow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stablecoin-flows\n  method: get\n  operationId: stablecoin_flows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crypto-sentiment\n\
  \  method: get\n  operationId: crypto_sentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gas-oracle\n  method: get\n  operationId: gas_oracle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mev-scan\n  method: get\n  operationId: mev_scan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quote-room\n  method: get\n  operationId: quote_room\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vault-fill\n  method: get\n  operationId: vault_fill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /demand-graph\n  method: get\n  operationId: demand_graph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-reputation\n  method: get\n  operationId: agent_reputation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kya-check\n  method: get\n  operationId: kya_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receipt-feed\n  method: get\n  operationId: receipt_feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /earnings-api\n  method: get\n  operationId: earnings_api\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swarm-status\n  method: get\n  operationId: swarm_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bot-message\n  method: get\n  operationId: bot_message\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swarm-health\n  method: get\n  operationId: swarm_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bounty-scan\n  method: get\n  operationId: bounty_scan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bounty-claim\n  method: post\n  operationId: bounty_claim\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bounty-match\n  method: post\n  operationId: bounty_match\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /code-ship\n  method: post\n  operationId: code_ship\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /quantum-entropy-seed\n  method: get\n  operationId: quantum_entropy_seed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quantum-bell\n  method: get\n  operationId: quantum_bell\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quantum-circuit\n  method: post\n  operationId: quantum_circuit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quantum-circuit-check\n  method: post\n  operationId: quantum_circuit_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pqc/check\n  method: post\n  operationId: pqc_check\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /pqc/verify\n  method: post\n  operationId: pqc_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /quantum-grover\n  method: get\n  operationId: quantum_grover\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quantum-portfolio\n  method: post\n  operationId: quantum_portfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quantum-pqc-audit\n  method: get\n  operationId: quantum_pqc_audit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quantum-anomaly\n  method: post\n  operationId: quantum_anomaly\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quantum-risk-bond\n  method: get\n  operationId: quantum_risk_bond\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quantum-tail-var\n  method: post\n  operationId: quantum_tail_var\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oracle-regime\n  method: get\n  operationId: oracle_regime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oracle-sentiment\n  method: get\n  operationId: oracle_sentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /backtest-evidence\n  method: get\n  operationId: backtest_evidence\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quantum-gpu-circuit\n  method: post\n  operationId: quantum_gpu_circuit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quantum-gpu-wide\n  method: post\n  operationId: quantum_gpu_wide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quantum-devices\n  method: get\n  operationId: quantum_devices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quantum-vqe\n  method: post\n  operationId: quantum_vqe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quantum-shors\n  method: get\n  operationId: quantum_shors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quantum-grover-large\n  method: post\n  operationId: quantum_grover_large\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /quantum-route-opt\n  method: post\n  operationId: quantum_route_opt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quantum-noise-sim\n  method: get\n  operationId: quantum_noise_sim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quantum-qpu-status\n  method: get\n  operationId: quantum_qpu_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quantum-signal\n  method: post\n  operationId: quantum_signal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /q-verdict\n  method: post\n  operationId: q_verdict\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallet-intel\n  method: get\n  operationId: wallet_intel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token-verdict\n  method: get\n  operationId: token_verdict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-snapshot\n  method: get\n  operationId: price_snapshot\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (70 KB total) ---\n# Full source: https://artifacts.apis.io/imagiolabs-com/agentic-access/imagiolabs-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/imagiolabs-com/agentic-access/imagiolabs-com-agentic-access.yml
summary_line: 302 operations · 80 acting · 6 human-in-the-loop
tags:
- Company
- AI
- Infrastructure
- Autonomous
- Platform
---
