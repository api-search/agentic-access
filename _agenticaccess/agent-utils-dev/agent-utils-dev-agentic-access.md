---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 2
api_specs:
- filename: agent-utils-dev-cron-api-openapi.yml
  format: yaml
  label: Agent Utils Cron API
  slug: agent-utils-dev-cron-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-cron-api-openapi.yml
- filename: agent-utils-dev-dates-api-openapi.yml
  format: yaml
  label: Agent Utils Dates API
  slug: agent-utils-dev-dates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-dates-api-openapi.yml
- filename: agent-utils-dev-demo-api-openapi.yml
  format: yaml
  label: Agent Utils Demo API
  slug: agent-utils-dev-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-demo-api-openapi.yml
- filename: agent-utils-dev-email-api-openapi.yml
  format: yaml
  label: Agent Utils Email API
  slug: agent-utils-dev-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-email-api-openapi.yml
- filename: agent-utils-dev-eol-api-openapi.yml
  format: yaml
  label: Agent Utils Eol API
  slug: agent-utils-dev-eol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-eol-api-openapi.yml
- filename: agent-utils-dev-github-actions-api-openapi.yml
  format: yaml
  label: Agent Utils Github Actions API
  slug: agent-utils-dev-github-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-github-actions-api-openapi.yml
- filename: agent-utils-dev-llm-api-openapi.yml
  format: yaml
  label: Agent Utils Llm API
  slug: agent-utils-dev-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-llm-api-openapi.yml
- filename: agent-utils-dev-npm-api-openapi.yml
  format: yaml
  label: Agent Utils Npm API
  slug: agent-utils-dev-npm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-npm-api-openapi.yml
- filename: agent-utils-dev-postgres-api-openapi.yml
  format: yaml
  label: Agent Utils Postgres API
  slug: agent-utils-dev-postgres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-postgres-api-openapi.yml
- filename: agent-utils-dev-robots-txt-api-openapi.yml
  format: yaml
  label: Agent Utils Robots.txt API
  slug: agent-utils-dev-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-robots-txt-api-openapi.yml
- filename: agent-utils-dev-unicode-api-openapi.yml
  format: yaml
  label: Agent Utils Unicode API
  slug: agent-utils-dev-unicode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-utils-dev/openapi/agent-utils-dev-unicode-api-openapi.yml
consequence_counts:
  read: 2
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Agent Utils Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Agent Utils exposes 20 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 18 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Agent Utils
provider_slug: agent-utils-dev
slug: agent-utils-dev-agentic-access
source_filename: agent-utils-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/agent-utils-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 18\n    connected: 2\n  by_consequence:\n    write: 18\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/cron\n  method: post\n  operationId: cron_next_runs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo/cron\n  method: post\n  operationId: cron_next_runs_demo\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/natural-date\n  method: post\n  operationId: parse_natural_date\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo/natural-date\n  method: post\n  operationId: parse_natural_date_demo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/crawl-permission\n  method: post\n  operationId:\
  \ check_crawl_permission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo/crawl-permission\n  method: post\n  operationId: check_crawl_permission_demo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packages\n  method: post\n  operationId: check_packages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/demo/packages\n  method: post\n  operationId: check_packages_demo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/llm-models\n  method: post\n  operationId: check_llm_models\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo/llm-models\n  method: post\n  operationId: check_llm_models_demo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email\n  method: post\n  operationId: validate_emails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demo/email\n  method: post\n  operationId: validate_emails_demo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eol\n  method: post\n  operationId: check_eol_versions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo/eol\n  method: post\n  operationId: check_eol_versions_demo\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hidden-unicode\n  method: post\n  operationId: scan_hidden_unicode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo/hidden-unicode\n  method: post\n  operationId: scan_hidden_unicode_demo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/github-actions-lint\n  method: post\n  operationId:\
  \ lint_github_actions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo/github-actions-lint\n  method: post\n  operationId: lint_github_actions_demo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/postgres-rls-lint\n  method: post\n  operationId: lint_postgres_rls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/demo/postgres-rls-lint\n  method: post\n  operationId: lint_postgres_rls_demo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/agent-utils-dev/agentic-access/agent-utils-dev-agentic-access.yml
summary_line: 20 operations · 18 acting
tags:
- Company
- AI Agents
- MCP
- x402
- Developer Tools
- Linting
- Security
- Utilities
- Pay-per-call
---
