---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 21
api_specs:
- filename: readient-dev-ai-agents-api-openapi.yml
  format: yaml
  label: Readient AI agents API
  slug: readient-dev-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-ai-agents-api-openapi.yml
- filename: readient-dev-ai-visits-api-openapi.yml
  format: yaml
  label: Readient AI visits API
  slug: readient-dev-ai-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-ai-visits-api-openapi.yml
- filename: readient-dev-by-a-link-alone-api-openapi.yml
  format: yaml
  label: Readient By a link alone API
  slug: readient-dev-by-a-link-alone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-by-a-link-alone-api-openapi.yml
- filename: readient-dev-changes-api-openapi.yml
  format: yaml
  label: Readient Changes API
  slug: readient-dev-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-changes-api-openapi.yml
- filename: readient-dev-checks-api-openapi.yml
  format: yaml
  label: Readient Checks API
  slug: readient-dev-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-checks-api-openapi.yml
- filename: readient-dev-files-and-pages-api-openapi.yml
  format: yaml
  label: Readient Files and pages API
  slug: readient-dev-files-and-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-files-and-pages-api-openapi.yml
- filename: readient-dev-pages-and-search-api-openapi.yml
  format: yaml
  label: Readient Pages and search API
  slug: readient-dev-pages-and-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-pages-and-search-api-openapi.yml
- filename: readient-dev-rules-for-ai-api-openapi.yml
  format: yaml
  label: Readient Rules for AI API
  slug: readient-dev-rules-for-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-rules-for-ai-api-openapi.yml
- filename: readient-dev-updates-api-openapi.yml
  format: yaml
  label: Readient Updates API
  slug: readient-dev-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-updates-api-openapi.yml
- filename: readient-dev-your-sites-api-openapi.yml
  format: yaml
  label: Readient Your sites API
  slug: readient-dev-your-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-your-sites-api-openapi.yml
consequence_counts:
  read: 21
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Readient Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'Readient exposes 33 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Readient
provider_slug: readient-dev
slug: readient-dev-agentic-access
source_filename: readient-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/readient-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    acting: 12\n    connected: 21\n  by_consequence:\n    write: 12\n    read: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/checks\n  method: post\n  operationId: create_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/checks/{host}\n  method: get\n  operationId: get_check\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents\n  method: get\n  operationId: list_agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agent}\n  method: get\n  operationId: get_agent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/verify\n  method: post\n  operationId: verify_agent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/llms-txt\n  method: post\n  operationId: write_llms_txt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/robots-txt\n  method: post\n  operationId: write_robots_txt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/markdown\n  method: post\n  operationId: write_markdown\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/changes\n  method: get\n  operationId: list_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites\n  method: get\n  operationId: list_sites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites\n  method: post\n  operationId: create_site\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{site}\n  method: get\n\
  \  operationId: get_site\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{site}\n  method: patch\n  operationId: update_site\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{site}\n  method: delete\n  operationId: delete_site\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{site}/install\n  method: get\n\
  \  operationId: get_install\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{site}/connect\n  method: post\n  operationId: connect_site\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{site}/pages\n  method: get\n  operationId: list_pages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{site}/pages/content\n  method: get\n  operationId: get_page_content\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{site}/pages/refresh\n  method: post\n  operationId: refresh_pages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{site}/jobs/{job}\n  method: get\n  operationId: get_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{site}/search\n  method: get\n  operationId: search_pages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{site}/rules\n\
  \  method: get\n  operationId: get_rules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{site}/rules\n  method: put\n  operationId: set_rules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{site}/visits\n  method: get\n  operationId: list_visits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{site}/visits/summary\n  method: get\n  operationId: get_visit_summary\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{site}/updates\n  method: get\n  operationId: list_updates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sites/{site}/updates/{update}/undo\n  method: post\n  operationId: undo_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sites/{site}/trial\n  method: get\n  operationId: get_trial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/check\n  method: get\n  operationId: check_by_link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/classify\n  method: get\n  operationId: classify_by_link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/search\n  method: get\n  operationId: search_pages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{host}.svg\n  method: get\n  operationId: get_badge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report/{host}.jwt\n  method: get\n  operationId: get_signed_report\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/readient-dev/agentic-access/readient-dev-agentic-access.yml
summary_line: 33 operations · 12 acting
tags:
- Company
- AI Agents
- Agent Readiness
- llms.txt
- Markdown
- Web Crawlers
- MCP
- Developer Tools
---
