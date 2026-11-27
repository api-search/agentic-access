---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 1
api_specs:
- filename: crawlconsole-com-agentic-commerce-api-openapi.yml
  format: yaml
  label: CrawlConsole Agentic commerce API
  slug: crawlconsole-com-agentic-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlconsole-com/openapi/crawlconsole-com-agentic-commerce-api-openapi.yml
- filename: crawlconsole-com-backlinks-api-openapi.yml
  format: yaml
  label: CrawlConsole Backlinks API
  slug: crawlconsole-com-backlinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlconsole-com/openapi/crawlconsole-com-backlinks-api-openapi.yml
- filename: crawlconsole-com-webmcp-api-openapi.yml
  format: yaml
  label: CrawlConsole Web MCP API
  slug: crawlconsole-com-webmcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlconsole-com/openapi/crawlconsole-com-webmcp-api-openapi.yml
consequence_counts:
  read: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CrawlConsole Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'CrawlConsole exposes 3 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CrawlConsole
provider_slug: crawlconsole-com
slug: crawlconsole-com-agentic-access
source_filename: crawlconsole-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/crawlconsole-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 1\n    acting: 2\n  by_consequence:\n    read: 1\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/domain-score\n  method: get\n  operationId: getDomainScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webmcp/check\n  method: post\n  operationId: checkWebMcpReadiness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ucp-checker/check\n  method: post\n  operationId: checkUcpReadiness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/crawlconsole-com/agentic-access/crawlconsole-com-agentic-access.yml
summary_line: 3 operations · 2 acting
tags:
- Company
- AI Agents
- Analytics
- SEO
- Web Crawlers
- Backlinks
- MCP
- WebMCP
---
