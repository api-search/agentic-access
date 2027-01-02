---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 2
api_specs:
- filename: salt19-com-agent-api-openapi.yml
  format: yaml
  label: SALT19 Agent API
  slug: salt19-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-agent-api-openapi.yml
- filename: salt19-com-ai-api-openapi.yml
  format: yaml
  label: SALT19 AI API
  slug: salt19-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-ai-api-openapi.yml
- filename: salt19-com-developer-tools-api-openapi.yml
  format: yaml
  label: SALT19 Developer Tools API
  slug: salt19-com-developer-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-developer-tools-api-openapi.yml
- filename: salt19-com-discovery-api-openapi.yml
  format: yaml
  label: SALT19 Discovery API
  slug: salt19-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-discovery-api-openapi.yml
- filename: salt19-com-fresh-state-api-openapi.yml
  format: yaml
  label: SALT19 Fresh State API
  slug: salt19-com-fresh-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-fresh-state-api-openapi.yml
- filename: salt19-com-github-api-openapi.yml
  format: yaml
  label: SALT19 GitHub API
  slug: salt19-com-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-github-api-openapi.yml
- filename: salt19-com-http-api-openapi.yml
  format: yaml
  label: SALT19 HTTP API
  slug: salt19-com-http-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-http-api-openapi.yml
- filename: salt19-com-npm-api-openapi.yml
  format: yaml
  label: SALT19 Npm API
  slug: salt19-com-npm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-npm-api-openapi.yml
- filename: salt19-com-proof402-api-openapi.yml
  format: yaml
  label: SALT19 Proof402 API
  slug: salt19-com-proof402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-proof402-api-openapi.yml
consequence_counts:
  physical: 2
  read: 2
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SALT19 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/agent-code-change-risk-gate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/agent-plan-verifier
operation_count: 28
overview: 'SALT19 exposes 28 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 24 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SALT19
provider_slug: salt19-com
slug: salt19-com-agentic-access
source_filename: salt19-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/salt19-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    acting: 26\n    connected: 2\n  by_consequence:\n    physical: 2\n    write: 24\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/agent-code-change-risk-gate\n  method: post\n  operationId: agent-code-change-risk-gate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/github-repo-preflight\n\
  \  method: post\n  operationId: github-repository-due-diligence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/model-memory-fit\n  method: post\n  operationId: model-memory-fit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/npm-package-intel\n  method: post\n  operationId: npm-package-intel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/url-http-preflight\n  method: post\n  operationId: url-http-preflight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-plan-verifier\n  method: post\n  operationId: agent-plan-verifier\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dependency-go-no-go\n  method: post\n  operationId: dependency-go-no-go\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-claim-output-verifier\n  method: post\n  operationId: agent-claim-output-verifier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/repo-adoption-go-no-go\n  method: post\n  operationId: repo-adoption-go-no-go\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dependency-upgrade-go-no-go\n  method: post\n \
  \ operationId: dependency-upgrade-go-no-go\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-decision-preflight\n  method: post\n  operationId: agent-decision-preflight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/commerce-decision\n  method: post\n  operationId: commerce-decision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/commerce-receipt\n  method: post\n  operationId: commerce-receipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/commerce-verify\n  method: post\n  operationId: commerce-verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/base-token-allowance\n  method: post\n  operationId: base-token-allowance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/base-token-balance\n  method: post\n  operationId: base-token-balance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/base-transaction-status\n  method: post\n  operationId: base-transaction-status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/base-wallet-balance\n  method: post\n  operationId: base-wallet-balance\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/base-contract-state\n  method: post\n  operationId: base-contract-state\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sec-recent-filings\n  method: post\n  operationId: sec-recent-filings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sec-company-facts\n  method: post\n  operationId: sec-company-facts\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nws-active-alerts\n  method: post\n  operationId: nws-active-alerts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usgs-earthquakes\n  method: post\n  operationId: usgs-earthquakes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/url-to-llm-markdown\n  method: post\n  operationId: url-to-llm-markdown\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/npm-package-facts\n  method: post\n  operationId: npm-package-facts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/github-repo-facts\n  method: post\n  operationId: github-repo-facts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /discover/find-tool\n  method: post\n  operationId: find-salt19-tool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /discover/pricing\n  method: get\n  operationId: salt19-pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/salt19-com/agentic-access/salt19-com-agentic-access.yml
summary_line: 28 operations · 26 acting
tags:
- Artificial Intelligence
- Autonomous Systems
- Governance
- Verification
- Research
---
