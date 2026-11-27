---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: crewai-amp-webhooks-asyncapi.yml
  format: yaml
  label: CrewAI AMP Webhook Streaming
  slug: crewai-amp-webhook-streaming
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/crewai-cloud/asyncapi/crewai-amp-webhooks-asyncapi.yml
- filename: crewai-cloud-blog-posts-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Blog Posts API
  slug: crewai-cloud-blog-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-blog-posts-api-openapi.yml
- filename: crewai-cloud-case-studies-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Case Studies API
  slug: crewai-cloud-case-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-case-studies-api-openapi.yml
- filename: crewai-cloud-events-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Events API
  slug: crewai-cloud-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-events-api-openapi.yml
- filename: crewai-cloud-health-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Health API
  slug: crewai-cloud-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-health-api-openapi.yml
- filename: crewai-cloud-webinars-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Webinars API
  slug: crewai-cloud-webinars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-webinars-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CrewAI Cloud Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'CrewAI Cloud exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CrewAI Cloud
provider_slug: crewai-cloud
slug: crewai-cloud-agentic-access
source_filename: crewai-cloud-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/crewai-cloud-blog-posts-api-openapi.yml, openapi/crewai-cloud-case-studies-api-openapi.yml,\n  openapi/crewai-cloud-events-api-openapi.yml, openapi/crewai-cloud-health-api-openapi.yml,\n  openapi/crewai-cloud-webinars-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /blog-posts\n  method: get\n  operationId: listBlogPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.blog.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case-studies\n  method: get\n  operationId:\
  \ listCaseStudies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.case-studies.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.events.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - api.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webinars\n  method: get\n  operationId: listWebinars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - content.webinars.read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/crewai-cloud/agentic-access/crewai-cloud-agentic-access.yml
summary_line: 5 operations
tags:
- AI Agents
- AI Agent Platform
- Agent Orchestration
- Multi-Agent Systems
- Agent Management Platform
- Managed Agents
- Automation
- Observability
- Human-in-the-Loop
- A2A
---
