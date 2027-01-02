---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 23
api_specs:
- filename: screenrove-com-checks-api-openapi.yml
  format: yaml
  label: Screenrove Checks API
  slug: screenrove-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-checks-api-openapi.yml
- filename: screenrove-com-comparisons-api-openapi.yml
  format: yaml
  label: Screenrove Comparisons API
  slug: screenrove-com-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-comparisons-api-openapi.yml
- filename: screenrove-com-emails-api-openapi.yml
  format: yaml
  label: Screenrove Emails API
  slug: screenrove-com-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-emails-api-openapi.yml
- filename: screenrove-com-flows-api-openapi.yml
  format: yaml
  label: Screenrove Flows API
  slug: screenrove-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-flows-api-openapi.yml
- filename: screenrove-com-handoffs-api-openapi.yml
  format: yaml
  label: Screenrove Handoffs API
  slug: screenrove-com-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-handoffs-api-openapi.yml
- filename: screenrove-com-logos-api-openapi.yml
  format: yaml
  label: Screenrove Logos API
  slug: screenrove-com-logos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-logos-api-openapi.yml
- filename: screenrove-com-motion-api-openapi.yml
  format: yaml
  label: Screenrove Motion API
  slug: screenrove-com-motion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-motion-api-openapi.yml
- filename: screenrove-com-names-api-openapi.yml
  format: yaml
  label: Screenrove Names API
  slug: screenrove-com-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-names-api-openapi.yml
- filename: screenrove-com-picks-api-openapi.yml
  format: yaml
  label: Screenrove Picks API
  slug: screenrove-com-picks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-picks-api-openapi.yml
- filename: screenrove-com-products-api-openapi.yml
  format: yaml
  label: Screenrove Products API
  slug: screenrove-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-products-api-openapi.yml
- filename: screenrove-com-recipes-api-openapi.yml
  format: yaml
  label: Screenrove Recipes API
  slug: screenrove-com-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-recipes-api-openapi.yml
- filename: screenrove-com-screens-api-openapi.yml
  format: yaml
  label: Screenrove Screens API
  slug: screenrove-com-screens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-screens-api-openapi.yml
- filename: screenrove-com-tags-api-openapi.yml
  format: yaml
  label: Screenrove Tags API
  slug: screenrove-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenrove-com/openapi/screenrove-com-tags-api-openapi.yml
consequence_counts:
  read: 23
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Screenrove Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'Screenrove exposes 28 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Screenrove
provider_slug: screenrove-com
slug: screenrove-com-agentic-access
source_filename: screenrove-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/screenrove-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 23\n    acting: 5\n  by_consequence:\n    read: 23\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{productId}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{productId}/design\n\
  \  method: get\n  operationId: getDesign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screens\n  method: get\n  operationId: searchScreens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tags\n  method: get\n  operationId: listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screens/{screenId}\n  method: get\n  operationId: getScreen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screens/{screenId}/related\n  method: get\n  operationId: findRelatedScreens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/screens/{screenId}/image\n  method: get\n  operationId: getScreenImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/flows\n  method: get\n  operationId: listFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/flows/{productId}\n  method: get\n  operationId: getFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/handoffs/{referenceId}\n  method: get\n  operationId: buildHandoff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/recipes\n  method:\
  \ post\n  operationId: buildRecipe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/picks\n  method: post\n  operationId: pickReference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/picks/{pickId}\n  method: get\n  operationId: waitForPick\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/picks/{pickId}/choice\n  method: post\n  operationId: choosePick\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/checks\n  method: post\n  operationId: checkMyUi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/comparisons\n  method: get\n  operationId: compareScreens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pricing\n  method: get\n  operationId: comparePricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/motion\n  method: get\n  operationId: searchMotion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/polish\n  method: post\n  operationId: suggestPolish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/motion/guidelines\n  method: get\n  operationId: getMotionGuidelines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/motion/{motionId}\n  method: get\n  operationId: getMotion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/emails\n  method: get\n  operationId: listEmailFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/emails/messages\n  method: get\n  operationId: searchEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/emails/{flowId}\n  method: get\n  operationId: getEmailFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/logos\n  method: get\n  operationId: searchLogos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/names\n  method: get\n  operationId: searchNames\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/names/patterns\n  method: get\n  operationId: namePatterns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/screenrove-com/agentic-access/screenrove-com-agentic-access.yml
summary_line: 28 operations · 5 acting
tags:
- Company
- Design
- UI
- Screens
---
