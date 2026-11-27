---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 23
api_specs:
- filename: findymail-contacts-api-openapi.yml
  format: yaml
  label: Findymail Contacts API
  slug: findymail-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-contacts-api-openapi.yml
- filename: findymail-email-finder-api-openapi.yml
  format: yaml
  label: Findymail Email Finder API
  slug: findymail-email-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-email-finder-api-openapi.yml
- filename: findymail-email-verifier-api-openapi.yml
  format: yaml
  label: Findymail Email Verifier API
  slug: findymail-email-verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-email-verifier-api-openapi.yml
- filename: findymail-exclusion-lists-api-openapi.yml
  format: yaml
  label: Findymail Exclusion Lists API
  slug: findymail-exclusion-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-exclusion-lists-api-openapi.yml
- filename: findymail-intellimatch-api-openapi.yml
  format: yaml
  label: Findymail Intellimatch API
  slug: findymail-intellimatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-intellimatch-api-openapi.yml
- filename: findymail-misc-api-openapi.yml
  format: yaml
  label: Findymail Misc API
  slug: findymail-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-misc-api-openapi.yml
- filename: findymail-phone-finder-api-openapi.yml
  format: yaml
  label: Findymail Phone Finder API
  slug: findymail-phone-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-phone-finder-api-openapi.yml
- filename: findymail-signals-api-openapi.yml
  format: yaml
  label: Findymail Signals API
  slug: findymail-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-signals-api-openapi.yml
- filename: findymail-technologies-api-openapi.yml
  format: yaml
  label: Findymail Technologies API
  slug: findymail-technologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-technologies-api-openapi.yml
- filename: findymail-usage-api-openapi.yml
  format: yaml
  label: Findymail Usage API
  slug: findymail-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-usage-api-openapi.yml
consequence_counts:
  read: 23
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Findymail Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 36
overview: 'Findymail exposes 36 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Findymail
provider_slug: findymail
slug: findymail-agentic-access
source_filename: findymail-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/findymail-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    acting: 13\n    connected: 23\n  by_consequence:\n    write: 13\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /api/verify\n  method: post\n  operationId: verifyAnEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lists\n  method: get\n  operationId: getTheListOfContactLists\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lists\n  method: post\n  operationId: createANewList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lists/{id}\n  method: put\n  operationId: updateAContactList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lists/{id}\n  method: delete\n  operationId: deleteAGivenList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/contacts/get/{id}\n  method: get\n  operationId: getContactsSaved\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/name\n  method: post\n  operationId: findFromName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/domain\n  method: post\n  operationId: findFromDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/business-profile\n  method: post\n  operationId: findFromBusinessProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intellimatch/exclusion-lists\n  method: get\n  operationId: getAllExclusionLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intellimatch/exclusion-lists\n  method: post\n  operationId: createANewExclusionList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intellimatch/exclusion-lists/{excludedDomainList_id}\n  method: get\n  operationId: getExclusionListDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intellimatch/exclusion-lists/{excludedDomainList_id}\n\
  \  method: put\n  operationId: updateAnExclusionList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intellimatch/exclusion-lists/{excludedDomainList_id}\n  method: delete\n  operationId: deleteAnExclusionList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intellimatch/domains\n  method: get\n  operationId: getExcludedDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intellimatch/domains\n  method:\
  \ post\n  operationId: addExcludedDomains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intellimatch/domains\n  method: delete\n  operationId: removeExcludedDomains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intellimatch/search\n  method: post\n  operationId: searchLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intellimatch/status\n  method: get\n  operationId: getExportStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intellimatch/data\n  method: get\n  operationId: getResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lookalike/search\n  method: post\n  operationId: searchLookalikeCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/reverse-email\n  method: post\n  operationId: reverseEmailLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search/company\n  method: post\n  operationId:\
  \ getCompanyInformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/employees\n  method: post\n  operationId: findEmployees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/phone\n  method: post\n  operationId: findPhone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/signals\n  method: get\n  operationId: listSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/signals/monitors\n  method: get\n  operationId: listMonitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/signals/monitors\n  method: post\n  operationId: createAMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/signals/monitors/{id}\n  method: patch\n  operationId: updateAMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/signals/monitors/{id}\n  method: delete\n  operationId: deleteAMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/signals/{id}\n  method: get\n  operationId: getASignal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/technologies/search\n  method: get\n  operationId: searchTechnologies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/technologies\n  method: post\n  operationId: lookupTechnologiesByDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credits\n  method: get\n  operationId: getRemainingCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/credits/report/summary\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/credits/report/team-summary\n  method: get\n  operationId: getTeamUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/findymail/agentic-access/findymail-agentic-access.yml
summary_line: 36 operations · 13 acting
tags:
- Company
- Email Finder
- B2B Data
- Lead Generation
---
