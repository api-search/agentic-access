---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 23
api_specs:
- filename: autoclipper-live-clips-api-openapi.yml
  format: yaml
  label: Autoclipper Clips API
  slug: autoclipper-live-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-clips-api-openapi.yml
- filename: autoclipper-live-community-library-api-openapi.yml
  format: yaml
  label: Autoclipper Community Library API
  slug: autoclipper-live-community-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-community-library-api-openapi.yml
- filename: autoclipper-live-cpm-api-openapi.yml
  format: yaml
  label: Autoclipper CPM API
  slug: autoclipper-live-cpm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-cpm-api-openapi.yml
- filename: autoclipper-live-library-api-openapi.yml
  format: yaml
  label: Autoclipper Library API
  slug: autoclipper-live-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-library-api-openapi.yml
- filename: autoclipper-live-link-api-openapi.yml
  format: yaml
  label: Autoclipper Link API
  slug: autoclipper-live-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-link-api-openapi.yml
- filename: autoclipper-live-networking-cortes-api-openapi.yml
  format: yaml
  label: Autoclipper Networking Cortes API
  slug: autoclipper-live-networking-cortes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-networking-cortes-api-openapi.yml
- filename: autoclipper-live-projects-api-openapi.yml
  format: yaml
  label: Autoclipper Projects API
  slug: autoclipper-live-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-projects-api-openapi.yml
- filename: autoclipper-live-short-links-api-openapi.yml
  format: yaml
  label: Autoclipper Short Links API
  slug: autoclipper-live-short-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-short-links-api-openapi.yml
- filename: autoclipper-live-templates-api-openapi.yml
  format: yaml
  label: Autoclipper Templates API
  slug: autoclipper-live-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-templates-api-openapi.yml
- filename: autoclipper-live-usage-api-openapi.yml
  format: yaml
  label: Autoclipper Usage API
  slug: autoclipper-live-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-usage-api-openapi.yml
- filename: autoclipper-live-webhooks-api-openapi.yml
  format: yaml
  label: Autoclipper Webhooks API
  slug: autoclipper-live-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 23
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Autoclipper Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/networking-cortes/users/provision
operation_count: 39
overview: 'Autoclipper exposes 39 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 15 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Autoclipper
provider_slug: autoclipper-live
slug: autoclipper-live-agentic-access
source_filename: autoclipper-live-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/autoclipper-live-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    acting: 16\n    connected: 23\n  by_consequence:\n    write: 15\n    read: 23\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/project\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/library\n  method: post\n  operationId: createLibrary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/library/{id}\n  method: get\n  operationId: getLibraryForBot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/project/{id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/community/libraries\n  method: get\n  operationId: listCommunityLibraries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/community/library/{id}\n  method: get\n  operationId: getCommunityLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/community/channels\n  method: get\n  operationId: listCommunityChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/community/channel/{id}\n  method: get\n  operationId: getCommunityChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/community/channel/{id}/libraries\n  method: get\n  operationId: listCommunityChannelLibraries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/community/check\n  method: get\n  operationId: checkCommunityLibrary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/community/tags\n  method: get\n  operationId: listCommunityTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brand-kits\n  method: get\n  operationId: listBrandKits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brand-kits\n\
  \  method: post\n  operationId: createBrandKit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/fonts\n  method: get\n  operationId: listFonts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filler-videos\n  method: get\n  operationId: listFillerVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subtitle-preview\n  method: post\n  operationId: renderSubtitlePreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/project/{id}/clip\n  method: post\n  operationId: createProjectClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clip/{id}/render\n  method: post\n  operationId: renderClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/community/library/{id}/remix\n  method: post\n  operationId: remixCommunityLibrary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cpm/terms\n  method: get\n  operationId: getCpmTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cpm/terms/accept\n  method: post\n  operationId: acceptCpmTerms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cpm/campaigns\n  method: get\n  operationId: listCpmCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/cpm/campaign/{id}\n  method: get\n  operationId: getCpmCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cpm/campaign/{id}/submission\n  method: post\n  operationId: createCpmSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cpm/submissions\n  method: get\n  operationId: listCpmSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cpm/wallet\n  method: get\n  operationId: getCpmWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/link/connection\n  method: get\n  operationId: getLinkConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/link/disconnect\n  method: post\n  operationId: disconnectLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/shorten\n  method: post\n  operationId: shortenUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/s/{code}\n\
  \  method: get\n  operationId: resolveShortLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/networking-cortes/users/provision\n  method: post\n  operationId: ncProvisionUser\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/networking-cortes/users/cancel\n  method: post\n  operationId: ncCancelUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/networking-cortes/users/plan\n  method: post\n  operationId: ncChangePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/networking-cortes/users/renew-credits\n  method: post\n  operationId: ncRenewCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/networking-cortes/users/by-email\n  method: get\n  operationId: ncGetUserByEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/networking-cortes/users/{externalUserId}\n\
  \  method: get\n  operationId: ncGetUserById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/networking-cortes/sso/token\n  method: post\n  operationId: ncMintSsoToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/autoclipper-live/agentic-access/autoclipper-live-agentic-access.yml
summary_line: 39 operations · 16 acting
tags:
- Company
- Video
- Artificial Intelligence
- Video Editing
- Short-Form Video
- Content Creation
- Social Media
- MCP
---
