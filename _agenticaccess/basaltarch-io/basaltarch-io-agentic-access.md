---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 8
api_specs:
- filename: basaltarch-io-generate-api-openapi.yml
  format: yaml
  label: Basalt Generate API
  slug: basaltarch-io-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-generate-api-openapi.yml
- filename: basaltarch-io-generate-from-repo-api-openapi.yml
  format: yaml
  label: Basalt Generate From Repo API
  slug: basaltarch-io-generate-from-repo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-generate-from-repo-api-openapi.yml
- filename: basaltarch-io-github-api-openapi.yml
  format: yaml
  label: Basalt GitHub API
  slug: basaltarch-io-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-github-api-openapi.yml
- filename: basaltarch-io-health-api-openapi.yml
  format: yaml
  label: Basalt Health API
  slug: basaltarch-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-health-api-openapi.yml
- filename: basaltarch-io-public-api-openapi.yml
  format: yaml
  label: Basalt Public API
  slug: basaltarch-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-public-api-openapi.yml
- filename: basaltarch-io-redeem-api-openapi.yml
  format: yaml
  label: Basalt Redeem API
  slug: basaltarch-io-redeem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-redeem-api-openapi.yml
- filename: basaltarch-io-refine-api-openapi.yml
  format: yaml
  label: Basalt Refine API
  slug: basaltarch-io-refine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-refine-api-openapi.yml
- filename: basaltarch-io-validate-api-openapi.yml
  format: yaml
  label: Basalt Validate API
  slug: basaltarch-io-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-validate-api-openapi.yml
consequence_counts:
  read: 8
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Basalt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Basalt exposes 16 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Basalt
provider_slug: basaltarch-io
slug: basaltarch-io-agentic-access
source_filename: basaltarch-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/basaltarch-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 8\n    acting: 8\n  by_consequence:\n    read: 8\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /redeem\n  method: post\n  operationId: redeem_redeem_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /github/connect\n  method: post\n  operationId: github_connect_github_connect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /github/status\n  method: get\n  operationId: github_status_github_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /github/repos\n  method: get\n  operationId: github_repos_github_repos_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /github/tree\n  method: get\n  operationId: github_tree_github_tree_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /github/file\n  method: get\n  operationId: github_file_github_file_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /github/commit\n  method: post\n  operationId: github_commit_github_commit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /github/owners\n  method: get\n  operationId: github_owners_github_owners_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /github/create-repo\n\
  \  method: post\n  operationId: github_create_repo_github_create_repo_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /github/save\n  method: post\n  operationId: github_save_github_save_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/diagram/{token}\n  method: get\n  operationId: public_diagram_public_diagram__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /generate\n  method: post\n\
  \  operationId: generate_generate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate-from-repo\n  method: post\n  operationId: generate_from_repo_generate_from_repo_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validate\n  method: post\n  operationId: validate_validate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refine\n  method: post\n  operationId: refine_refine_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/basaltarch-io/agentic-access/basaltarch-io-agentic-access.yml
summary_line: 16 operations · 8 acting
tags:
- Artificial Intelligence
- System Architecture
- Compliance
- Diagramming
- Industrial Control
---
