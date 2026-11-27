---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 34
api_specs:
- filename: craftingeventfinder-com-account-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Account API
  slug: craftingeventfinder-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-account-api-openapi.yml
- filename: craftingeventfinder-com-admin-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Admin API
  slug: craftingeventfinder-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-admin-api-openapi.yml
- filename: craftingeventfinder-com-auth-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Auth API
  slug: craftingeventfinder-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-auth-api-openapi.yml
- filename: craftingeventfinder-com-events-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Events API
  slug: craftingeventfinder-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-events-api-openapi.yml
- filename: craftingeventfinder-com-mcp-api-openapi.yml
  format: yaml
  label: Crafting Event Finder MCP API
  slug: craftingeventfinder-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-mcp-api-openapi.yml
- filename: craftingeventfinder-com-network-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Network API
  slug: craftingeventfinder-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-network-api-openapi.yml
- filename: craftingeventfinder-com-organizers-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Organizers API
  slug: craftingeventfinder-com-organizers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-organizers-api-openapi.yml
- filename: craftingeventfinder-com-platform-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Platform API
  slug: craftingeventfinder-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-platform-api-openapi.yml
- filename: craftingeventfinder-com-preferences-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Preferences API
  slug: craftingeventfinder-com-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-preferences-api-openapi.yml
- filename: craftingeventfinder-com-submissions-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Submissions API
  slug: craftingeventfinder-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-submissions-api-openapi.yml
- filename: craftingeventfinder-com-taxonomy-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Taxonomy API
  slug: craftingeventfinder-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-taxonomy-api-openapi.yml
consequence_counts:
  read: 34
  safety-critical: 1
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Crafting Event Finder Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/preferences
operation_count: 60
overview: 'Crafting Event Finder exposes 60 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read, 25 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Crafting Event Finder
provider_slug: craftingeventfinder-com
slug: craftingeventfinder-com-agentic-access
source_filename: craftingeventfinder-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/craftingeventfinder-com-account-api-openapi.yml, openapi/craftingeventfinder-com-auth-api-openapi.yml,\n  openapi/craftingeventfinder-com-events-api-openapi.yml, openapi/craftingeventfinder-com-mcp-api-openapi.yml,\n  openapi/craftingeventfinder-com-network-api-openapi.yml, openapi/craftingeventfinder-com-organizers-api-openapi.yml,\n  openapi/craftingeventfinder-com-platform-api-openapi.yml, openapi/craftingeventfinder-com-preferences-api-openapi.yml,\n  openapi/craftingeventfinder-com-submissions-api-openapi.yml, openapi/craftingeventfinder-com-taxonomy-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 60\n  by_action_class:\n    connected: 34\n    acting: 26\n  by_consequence:\n\
  \    read: 34\n    write: 25\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/account\n  method: get\n  operationId: getApiAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account\n  method: patch\n  operationId: patchApiAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account\n  method: delete\n  operationId: deleteApiAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/account/claims\n  method: get\n  operationId: getApiAccountClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/events\n  method: get\n  operationId: getApiAccountEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/events\n  method: post\n  operationId: postApiAccountEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/events/{id}\n  method: get\n  operationId: getApiAccountEventsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/events/{id}\n  method: patch\n  operationId: patchApiAccountEventsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/events/{id}/cancel\n  method: post\n  operationId: postApiAccountEventsByIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/events/{id}/images\n  method: get\n  operationId: getApiAccountEventsByIdImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/events/{id}/images\n  method: post\n  operationId: postApiAccountEventsByIdImages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/events/{id}/images/{imageId}\n  method: patch\n  operationId: patchApiAccountEventsByIdImagesByImageId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/events/{id}/images/{imageId}\n  method: delete\n  operationId: deleteApiAccountEventsByIdImagesByImageId\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/profile\n  method: get\n  operationId: getApiAccountProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/profile\n  method: patch\n  operationId: patchApiAccountProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/profile/avatar\n  method: post\n  operationId: postApiAccountProfileAvatar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/profile/avatar\n  method: delete\n  operationId: deleteApiAccountProfileAvatar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/profile/avatar/shuffle\n  method: post\n  operationId: postApiAccountProfileAvatarShuffle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/recommended\n\
  \  method: get\n  operationId: getApiAccountRecommended\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/saved\n  method: get\n  operationId: getApiAccountSaved\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/saved/ids\n  method: get\n  operationId: getApiAccountSavedIds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/suggestions\n  method: get\n  operationId: getApiAccountSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events/{slug}/claim\n  method: post\n  operationId: postApiEventsBySlugClaim\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/events/{slug}/save\n  method: put\n  operationId: putApiEventsBySlugSave\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/events/{slug}/save\n  method: delete\n  operationId: deleteApiEventsBySlugSave\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/login\n\
  \  method: post\n  operationId: postApiAuthLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/logout\n  method: post\n  operationId: postApiAuthLogout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/me\n  method: get\n  operationId: getApiAuthMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/verify\n  method: post\n  operationId: postApiAuthVerify\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/verify-code\n  method: post\n  operationId: postApiAuthVerifyCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/events\n  method: get\n  operationId: getApiEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events/counts\n  method: get\n  operationId: getApiEventsCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/events/counts/crafts\n  method: get\n  operationId: getApiEventsCountsCrafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events/online-band\n  method: get\n  operationId: getApiEventsOnlineBand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events/{slug}\n  method: get\n  operationId: getApiEventsBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events/{slug}/calendar.ics\n  method: get\n  operationId: getApiEventsBySlugCalendarIcs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events/{slug}/contact\n\
  \  method: get\n  operationId: getApiEventsBySlugContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events/{slug}/corrections\n  method: post\n  operationId: postApiEventsBySlugCorrections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/events/{slug}/join\n  method: get\n  operationId: getApiEventsBySlugJoin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events/{slug}/similar\n  method: get\n  operationId: getApiEventsBySlugSimilar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events/{slug}/not-listed\n  method: get\n  operationId: getApiEventsBySlugNotListed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/online-events\n  method: get\n  operationId: getApiOnlineEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/places\n  method: get\n  operationId: getApiPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: postApiMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/network/v1/event-demand\n  method: get\n  operationId: getApiNetworkV1EventDemand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/network/v1/feed\n  method: get\n  operationId: getApiNetworkV1Feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/network/v1/stat-chips\n  method: get\n  operationId: getApiNetworkV1StatChips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/invites/{token}\n  method: get\n  operationId: getApiInvitesByToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/invites/{token}/claim\n  method: post\n  operationId: postApiInvitesByTokenClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizers/{slug}\n  method: get\n  operationId: getApiOrganizersBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/appearance\n  method: get\n  operationId: getApiAppearance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/location/guess\n  method: get\n  operationId: getApiLocationGuess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getApiHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tenant\n  method: get\n  operationId: getApiTenant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/preferences\n  method: get\n  operationId: getApiPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/preferences\n  method: put\n  operationId: putApiPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/preferences\n  method: patch\n  operationId: patchApiPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/preferences\n  method: delete\n  operationId: deleteApiPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/submissions\n  method: post\n  operationId: postApiSubmissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/taxonomy\n  method: get\n  operationId: getApiTaxonomy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/craftingeventfinder-com/agentic-access/craftingeventfinder-com-agentic-access.yml
summary_line: 60 operations · 26 acting · 1 human-in-the-loop
tags:
- Company
- Crafting
- Event
- Event Discovery
- Directory
- Quilting
- Knitting
- MCP
---
