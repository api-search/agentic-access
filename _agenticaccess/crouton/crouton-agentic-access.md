---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 28
api_specs:
- filename: crouton-badges-api-openapi.yml
  format: yaml
  label: Crouton Badges API
  slug: crouton-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-badges-api-openapi.yml
- filename: crouton-lists-api-openapi.yml
  format: yaml
  label: Crouton Lists API
  slug: crouton-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-lists-api-openapi.yml
- filename: crouton-locations-api-openapi.yml
  format: yaml
  label: Crouton Locations API
  slug: crouton-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-locations-api-openapi.yml
- filename: crouton-open-headcount-api-openapi.yml
  format: yaml
  label: Crouton Open Headcount API
  slug: crouton-open-headcount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-open-headcount-api-openapi.yml
- filename: crouton-org-views-api-openapi.yml
  format: yaml
  label: Crouton Org Views API
  slug: crouton-org-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-org-views-api-openapi.yml
- filename: crouton-organization-api-openapi.yml
  format: yaml
  label: Crouton Organization API
  slug: crouton-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-organization-api-openapi.yml
- filename: crouton-people-views-api-openapi.yml
  format: yaml
  label: Crouton People Views API
  slug: crouton-people-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-people-views-api-openapi.yml
- filename: crouton-profiles-api-openapi.yml
  format: yaml
  label: Crouton Profiles API
  slug: crouton-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-profiles-api-openapi.yml
- filename: crouton-teams-api-openapi.yml
  format: yaml
  label: Crouton Teams API
  slug: crouton-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crouton/openapi/crouton-teams-api-openapi.yml
consequence_counts:
  read: 28
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Crouton Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 45
overview: 'Crouton exposes 45 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Crouton
provider_slug: crouton
slug: crouton-agentic-access
source_filename: crouton-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: generated\nsource: openapi/crouton-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 28\n    acting: 17\n  by_consequence:\n    read: 28\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /profiles\n  method: get\n  operationId: listProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles/{profileId}\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles/{profileId}\n  method: post\n\
  \  operationId: editProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiles/for-user/{userId}\n  method: get\n  operationId: getProfileForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles/{profileId}/picture\n  method: post\n  operationId: uploadProfilePicture\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiles/{profileId}/description\n  method: get\n  operationId: getProfileDescription\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles/{profileId}/description\n  method: post\n  operationId: editProfileDescription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams\n  method: get\n  operationId: listTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teamId}\n  method: get\n  operationId: getTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{teamId}\n  method: post\n  operationId: editTeam\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{teamId}/picture\n  method: post\n  operationId: uploadTeamPicture\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /locations\n  method: get\n  operationId: listLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /locations/{locationId}\n  method: get\n  operationId: getLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /locations/{locationId}\n  method: post\n  operationId: editLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /locations/{locationId}/picture\n  method: post\n  operationId: uploadLocationPicture\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /badges\n  method: get\n  operationId: listBadges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /badges\n  method: post\n  operationId: createBadge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /badges/{badgeId}\n  method: get\n  operationId: getBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badges/{badgeId}/publish\n  method: post\n  operationId: publishBadge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /badges/{badgeId}/unpublish\n  method: post\n  operationId: unpublishBadge\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /badges/{badgeId}/awards\n  method: get\n  operationId: listBadgeAwards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badges/{badgeId}/awards\n  method: post\n  operationId: awardBadge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /badge-awards/for-user/{userId}\n  method: get\n  operationId: listBadgeAwardsForUser\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists\n  method: get\n  operationId: listLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/{listId}\n  method: get\n  operationId: getList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/{listId}/rows\n  method: get\n  operationId: listListRows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org-views\n  method: get\n  operationId: listOrgViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org-views/{orgViewId}\n  method: get\n  operationId: getOrgView\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org-views/{orgViewId}/teams\n  method: get\n  operationId: listOrgViewTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org-views/{orgViewId}/teams/{teamId}/headcount-summary\n  method: get\n  operationId: getOrgViewTeamHeadcountSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org-views/{orgViewId}/teams/{teamId}/headcount-details\n  method: get\n  operationId: listOrgViewTeamHeadcountDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org-views/{orgViewId}/assignments\n  method: get\n  operationId: listOrgViewAssignments\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org-views/{orgViewId}/users/{userId}/assignments\n  method: get\n  operationId: listOrgViewAssignmentsForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people-views\n  method: get\n  operationId: listPeopleViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people-views/{peopleViewId}\n  method: get\n  operationId: getPeopleView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people-views/{peopleViewId}/users/{userId}/relationships\n  method: get\n  operationId: listPeopleViewRelationshipsForUser\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /open-headcount\n  method: get\n  operationId: listOpenHeadcount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /open-headcount\n  method: post\n  operationId: createOpenHeadcount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-headcount/{headcountId}\n  method: get\n  operationId: getOpenHeadcount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /open-headcount/{headcountId}\n  method: post\n  operationId:\
  \ updateOpenHeadcount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-headcount/{headcountId}/status\n  method: post\n  operationId: updateOpenHeadcountStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-headcount/{headcountId}/team-links\n  method: post\n  operationId: upsertOpenHeadcountTeamLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /open-headcount/{headcountId}/team-links/{teamLinkId}/delete\n  method: post\n  operationId: deleteOpenHeadcountTeamLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-headcount/{headcountId}/delete\n  method: post\n  operationId: deleteOpenHeadcount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organization\n  method: get\n  operationId: getCurrentOrganization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/crouton/agentic-access/crouton-agentic-access.yml
summary_line: 45 operations · 17 acting
tags:
- Company
- Operations
- Org Data
- People Operations
- Resource Allocation
- Workforce Planning
- MCP
---
