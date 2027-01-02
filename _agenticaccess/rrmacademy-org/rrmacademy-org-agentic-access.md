---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 6
api_specs:
- filename: rrmacademy-org-articles-api-openapi.yml
  format: yaml
  label: RRM Academy Articles API
  slug: rrmacademy-org-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-articles-api-openapi.yml
- filename: rrmacademy-org-ask-api-openapi.yml
  format: yaml
  label: RRM Academy Ask API
  slug: rrmacademy-org-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-ask-api-openapi.yml
- filename: rrmacademy-org-bulk-api-openapi.yml
  format: yaml
  label: RRM Academy Bulk API
  slug: rrmacademy-org-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-bulk-api-openapi.yml
- filename: rrmacademy-org-health-api-openapi.yml
  format: yaml
  label: RRM Academy Health API
  slug: rrmacademy-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-health-api-openapi.yml
- filename: rrmacademy-org-mcp-api-openapi.yml
  format: yaml
  label: RRM Academy MCP API
  slug: rrmacademy-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-mcp-api-openapi.yml
- filename: rrmacademy-org-mutations-api-openapi.yml
  format: yaml
  label: RRM Academy Mutations API
  slug: rrmacademy-org-mutations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-mutations-api-openapi.yml
consequence_counts:
  read: 6
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RRM Academy Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'RRM Academy exposes 23 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RRM Academy
provider_slug: rrmacademy-org
slug: rrmacademy-org-agentic-access
source_filename: rrmacademy-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/rrmacademy-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 6\n    acting: 17\n  by_consequence:\n    read: 6\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /api/ask\n  method: get\n  operationId: ask_capability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ask\n  method: post\n  operationId: ask_query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/articles\n  method: get\n  operationId: list_articles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/articles/bulk\n  method: get\n  operationId: bulk_articles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bulk\n  method: get\n  operationId: bulk_articles_alias\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ask/sandbox\n  method: post\n  operationId: ask_sandbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp_invoke\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/contact/submit\n  method: post\n  operationId: contact_submit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/newsletter/subscribe\n\
  \  method: post\n  operationId: newsletter_subscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/community/posts\n  method: post\n  operationId: community_posts_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/community/posts\n  method: patch\n  operationId: community_posts_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /api/community/posts\n  method: delete\n  operationId: community_posts_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/community/comments\n  method: post\n  operationId: community_comments_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/community/comments\n  method: patch\n  operationId: community_comments_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/community/comments\n  method: delete\n  operationId: community_comments_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/community/reactions\n  method: post\n  operationId: community_reactions_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/community/reactions\n  method: delete\n  operationId: community_reactions_delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/saved\n  method: post\n  operationId: saved_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/saved\n  method: delete\n  operationId: saved_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/signup\n  method: post\n  operationId:\
  \ auth_signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/verify-email\n  method: get\n  operationId: auth_verify_email_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/verify-email\n  method: post\n  operationId: auth_verify_email\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rrmacademy-org/agentic-access/rrmacademy-org-agentic-access.yml
summary_line: 23 operations · 17 acting
tags:
- Education
- Health
- Reproductive Medicine
- Non-Profit
- Community
---
