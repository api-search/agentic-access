---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 12
api_specs:
- filename: 1clickwebsite-ai-lead-gen-api-openapi.yml
  format: yaml
  label: 1ClickWebsite.ai Lead Gen API
  slug: 1clickwebsite-ai-lead-gen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickwebsite-ai/openapi/1clickwebsite-ai-lead-gen-api-openapi.yml
- filename: 1clickwebsite-ai-resources-api-openapi.yml
  format: yaml
  label: 1ClickWebsite.ai Resources API
  slug: 1clickwebsite-ai-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickwebsite-ai/openapi/1clickwebsite-ai-resources-api-openapi.yml
- filename: 1clickwebsite-ai-site-creation-api-openapi.yml
  format: yaml
  label: 1ClickWebsite.ai Site Creation API
  slug: 1clickwebsite-ai-site-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickwebsite-ai/openapi/1clickwebsite-ai-site-creation-api-openapi.yml
- filename: 1clickwebsite-ai-white-label-agency-api-openapi.yml
  format: yaml
  label: 1ClickWebsite.ai White-label Agency API
  slug: 1clickwebsite-ai-white-label-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1clickwebsite-ai/openapi/1clickwebsite-ai-white-label-agency-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 1ClickWebsite.ai Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/provision
operation_count: 22
overview: '1ClickWebsite.ai exposes 22 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 1ClickWebsite.ai
provider_slug: 1clickwebsite-ai
slug: 1clickwebsite-ai-agentic-access
source_filename: 1clickwebsite-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/1clickwebsite-ai-lead-gen-api-openapi.yml, openapi/1clickwebsite-ai-resources-api-openapi.yml,\n  openapi/1clickwebsite-ai-site-creation-api-openapi.yml, openapi/1clickwebsite-ai-site-editing-ocf-api-openapi.yml,\n  openapi/1clickwebsite-ai-site-editing-wordpress-api-openapi.yml, openapi/1clickwebsite-ai-white-label-agency-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 12\n    acting: 10\n  by_consequence:\n    read: 12\n    write: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/lead-gen/templates\n  method: get\n  operationId: listLeadGenTemplates\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead-gen/batches\n  method: post\n  operationId: createLeadGenBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lead-gen/batches\n  method: get\n  operationId: listLeadGenBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead-gen/batches/{batchId}\n  method: get\n  operationId: getLeadGenBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead-gen/batches/{batchId}\n  method: patch\n  operationId: updateLeadGenBatch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lead-gen/batches/{batchId}/process\n  method: post\n  operationId: processLeadGenBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai-agent-guide\n  method: get\n  operationId: getAiAgentGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/templates\n  method: get\n  operationId: listSiteTemplates\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/provision\n  method: post\n  operationId: createSite\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/provision/{siteId}\n  method: get\n  operationId: getSiteStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/integrations/site-status\n  method: post\n  operationId: postSiteStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/ocf/v1/schema\n  method: get\n  operationId: readOcfSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/ocf/v1/state\n  method: get\n  operationId: readOcfState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/ocf/v1/state\n  method: post\n  operationId: updateOcfState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/ocf/v1/validate\n  method: post\n  operationId: validateOcfState\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/ocf/v1/cache/clear\n  method: post\n  operationId: clearSiteCache\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wp-json/wp/v2/{postType}\n  method: get\n  operationId: listCmsRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wp-json/wp/v2/{postType}\n  method: post\n  operationId: createCmsRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /wp-json/ocf/v1/posts/{postId}/seo\n  method: patch\n  operationId: updatePostSeo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agency/v1/templates\n  method: get\n  operationId: getAgencyTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agency/v1/site-requests\n  method: post\n  operationId: createAgencySiteRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/agency/v1/site-requests/{requestId}\n  method: get\n  operationId: getAgencySiteRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/1clickwebsite-ai/agentic-access/1clickwebsite-ai-agentic-access.yml
summary_line: 22 operations · 10 acting
tags:
- Company
- SEO
- WordPress
- Agency
- Automation
---
