---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: howtoaijobs-com-ask-api-openapi.yml
  format: yaml
  label: HowToAIjob Ask API
  slug: howtoaijobs-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-ask-api-openapi.yml
- filename: howtoaijobs-com-badge-api-openapi.yml
  format: yaml
  label: HowToAIjob Badge API
  slug: howtoaijobs-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-badge-api-openapi.yml
- filename: howtoaijobs-com-changelog-api-openapi.yml
  format: yaml
  label: HowToAIjob Changelog API
  slug: howtoaijobs-com-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-changelog-api-openapi.yml
- filename: howtoaijobs-com-domain-check-api-openapi.yml
  format: yaml
  label: HowToAIjob Domain Check API
  slug: howtoaijobs-com-domain-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-domain-check-api-openapi.yml
- filename: howtoaijobs-com-eligibility-json-api-openapi.yml
  format: yaml
  label: HowToAIjob Eligibility.json API
  slug: howtoaijobs-com-eligibility-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-eligibility-json-api-openapi.yml
- filename: howtoaijobs-com-feed-api-openapi.yml
  format: yaml
  label: HowToAIjob Feed API
  slug: howtoaijobs-com-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-feed-api-openapi.yml
- filename: howtoaijobs-com-jobs-json-api-openapi.yml
  format: yaml
  label: HowToAIjob Jobs.json API
  slug: howtoaijobs-com-jobs-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-jobs-json-api-openapi.yml
- filename: howtoaijobs-com-live-jobs-json-api-openapi.yml
  format: yaml
  label: HowToAIjob Live Jobs.json API
  slug: howtoaijobs-com-live-jobs-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-live-jobs-json-api-openapi.yml
- filename: howtoaijobs-com-live-jobs-meta-json-api-openapi.yml
  format: yaml
  label: HowToAIjob Live Jobs Meta.json API
  slug: howtoaijobs-com-live-jobs-meta-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-live-jobs-meta-json-api-openapi.yml
- filename: howtoaijobs-com-markdown-api-openapi.yml
  format: yaml
  label: HowToAIjob Markdown API
  slug: howtoaijobs-com-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-markdown-api-openapi.yml
- filename: howtoaijobs-com-mcp-api-openapi.yml
  format: yaml
  label: HowToAIjob MCP API
  slug: howtoaijobs-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/howtoaijobs-com/openapi/howtoaijobs-com-mcp-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HowToAIjob Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'HowToAIjob exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HowToAIjob
provider_slug: howtoaijobs-com
slug: howtoaijobs-com-agentic-access
source_filename: howtoaijobs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/howtoaijobs-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 10\n    acting: 1\n  by_consequence:\n    read: 10\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/ask\n  method: get\n  operationId: askHowToAIjob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/feed\n  method: get\n  operationId: getFilteredAiJobsFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n \
  \ operationId: callMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/markdown\n  method: get\n  operationId: getPageAsMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/badge\n  method: get\n  operationId: getLiveSvgBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eligibility.json\n  method: get\n  operationId: getCountryEligibilityMatrix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs.json\n  method:\
  \ get\n  operationId: getCuratedPlatforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live-jobs-meta.json\n  method: get\n  operationId: getLiveJobsMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live-jobs.json\n  method: get\n  operationId: getAllLiveAiJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/domain-check\n  method: get\n  operationId: checkHiringDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/changelog\n  method: get\n  operationId: getDirectoryCaptureChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/howtoaijobs-com/agentic-access/howtoaijobs-com-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Company
- AI
- Jobs
- Remote
- Directory
---
