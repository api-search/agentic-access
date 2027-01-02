---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 1
api_specs:
- filename: searchcode-com-code-analyze-api-openapi.yml
  format: yaml
  label: Searchcode Code Analyze API
  slug: searchcode-com-code-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-analyze-api-openapi.yml
- filename: searchcode-com-code-file-tree-api-openapi.yml
  format: yaml
  label: Searchcode Code File Tree API
  slug: searchcode-com-code-file-tree-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-file-tree-api-openapi.yml
- filename: searchcode-com-code-find-usages-api-openapi.yml
  format: yaml
  label: Searchcode Code Find Usages API
  slug: searchcode-com-code-find-usages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-find-usages-api-openapi.yml
- filename: searchcode-com-code-get-file-api-openapi.yml
  format: yaml
  label: Searchcode Code Get File API
  slug: searchcode-com-code-get-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-get-file-api-openapi.yml
- filename: searchcode-com-code-get-files-api-openapi.yml
  format: yaml
  label: Searchcode Code Get Files API
  slug: searchcode-com-code-get-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-get-files-api-openapi.yml
- filename: searchcode-com-code-get-findings-api-openapi.yml
  format: yaml
  label: Searchcode Code Get Findings API
  slug: searchcode-com-code-get-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-get-findings-api-openapi.yml
- filename: searchcode-com-code-search-api-openapi.yml
  format: yaml
  label: Searchcode Code Search API
  slug: searchcode-com-code-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-search-api-openapi.yml
consequence_counts:
  read: 1
  safety-critical: 2
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Searchcode Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/code_file_tree
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/code_get_findings
operation_count: 7
overview: 'Searchcode exposes 7 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 4 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Searchcode
provider_slug: searchcode-com
slug: searchcode-com-agentic-access
source_filename: searchcode-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/searchcode-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 6\n    connected: 1\n  by_consequence:\n    write: 4\n    safety-critical: 2\n    read: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/code_analyze\n  method: post\n  operationId: code_analyze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/code_file_tree\n  method: post\n  operationId: code_file_tree\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/code_find_usages\n  method: post\n  operationId: code_find_usages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/code_get_file\n  method: post\n  operationId: code_get_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/code_get_files\n  method: post\n  operationId: code_get_files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/code_get_findings\n  method: post\n  operationId: code_get_findings\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/code_search\n  method: post\n  operationId: code_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/searchcode-com/agentic-access/searchcode-com-agentic-access.yml
summary_line: 7 operations · 6 acting · 2 human-in-the-loop
tags:
- Code Intelligence
- Search
- LLM
- Developer Tools
---
