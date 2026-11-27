---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 44
api_specs:
- filename: worldcat-bibliographic-resources-api-openapi.yml
  format: yaml
  label: WorldCat Bibliographic Resources API
  slug: worldcat-bibliographic-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-bibliographic-resources-api-openapi.yml
- filename: worldcat-local-bib-resources-api-openapi.yml
  format: yaml
  label: WorldCat Local Bib Resources API
  slug: worldcat-local-bib-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-local-bib-resources-api-openapi.yml
- filename: worldcat-local-holdings-resources-api-openapi.yml
  format: yaml
  label: WorldCat Local Holdings Resources API
  slug: worldcat-local-holdings-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-local-holdings-resources-api-openapi.yml
- filename: worldcat-manage-bibliographic-records-api-openapi.yml
  format: yaml
  label: WorldCat Manage Bibliographic Records API
  slug: worldcat-manage-bibliographic-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-manage-bibliographic-records-api-openapi.yml
- filename: worldcat-manage-institution-api-openapi.yml
  format: yaml
  label: WorldCat Manage Institution API
  slug: worldcat-manage-institution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-manage-institution-api-openapi.yml
- filename: worldcat-manage-local-bibliographic-data-api-openapi.yml
  format: yaml
  label: WorldCat Manage Local Bibliographic Data API
  slug: worldcat-manage-local-bibliographic-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-manage-local-bibliographic-data-api-openapi.yml
- filename: worldcat-manage-local-holdings-records-api-openapi.yml
  format: yaml
  label: WorldCat Manage Local Holdings Records API
  slug: worldcat-manage-local-holdings-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-manage-local-holdings-records-api-openapi.yml
- filename: worldcat-member-enabled-collections-api-openapi.yml
  format: yaml
  label: WorldCat Member Enabled Collections API
  slug: worldcat-member-enabled-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-member-enabled-collections-api-openapi.yml
- filename: worldcat-member-enabled-providers-api-openapi.yml
  format: yaml
  label: WorldCat Member Enabled Providers API
  slug: worldcat-member-enabled-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-member-enabled-providers-api-openapi.yml
- filename: worldcat-member-enabled-title-by-openurl-api-openapi.yml
  format: yaml
  label: WorldCat Member Enabled Title by OpenURL API
  slug: worldcat-member-enabled-title-by-openurl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-member-enabled-title-by-openurl-api-openapi.yml
- filename: worldcat-member-enabled-titles-api-openapi.yml
  format: yaml
  label: WorldCat Member Enabled Titles API
  slug: worldcat-member-enabled-titles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-member-enabled-titles-api-openapi.yml
- filename: worldcat-member-enabled-titles-by-openurl-api-openapi.yml
  format: yaml
  label: WorldCat Member Enabled Titles by OpenURL API
  slug: worldcat-member-enabled-titles-by-openurl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-member-enabled-titles-by-openurl-api-openapi.yml
- filename: worldcat-member-general-holdings-api-openapi.yml
  format: yaml
  label: WorldCat Member General Holdings API
  slug: worldcat-member-general-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-member-general-holdings-api-openapi.yml
- filename: worldcat-member-shared-print-holdings-api-openapi.yml
  format: yaml
  label: WorldCat Member Shared Print Holdings API
  slug: worldcat-member-shared-print-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-member-shared-print-holdings-api-openapi.yml
- filename: worldcat-retrieve-entity-api-openapi.yml
  format: yaml
  label: WorldCat Retrieve entity API
  slug: worldcat-retrieve-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-retrieve-entity-api-openapi.yml
- filename: worldcat-search-bibliographic-resources-api-openapi.yml
  format: yaml
  label: WorldCat Search Bibliographic Resources API
  slug: worldcat-search-bibliographic-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-search-bibliographic-resources-api-openapi.yml
- filename: worldcat-search-local-holdings-resources-api-openapi.yml
  format: yaml
  label: WorldCat Search Local Holdings Resources API
  slug: worldcat-search-local-holdings-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-search-local-holdings-resources-api-openapi.yml
- filename: worldcat-search-member-general-holdings-api-openapi.yml
  format: yaml
  label: WorldCat Search Member General Holdings API
  slug: worldcat-search-member-general-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-search-member-general-holdings-api-openapi.yml
- filename: worldcat-search-member-shared-print-holdings-api-openapi.yml
  format: yaml
  label: WorldCat Search Member Shared Print Holdings API
  slug: worldcat-search-member-shared-print-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldcat/openapi/worldcat-search-member-shared-print-holdings-api-openapi.yml
consequence_counts:
  read: 44
  safety-critical: 4
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: WorldCat Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /worldcat/manage/lbds/{controlNumber}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /worldcat/manage/lbds/{controlNumber}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /worldcat/manage/lhrs/{controlNumber}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /worldcat/manage/lhrs/{controlNumber}
operation_count: 58
overview: 'WorldCat exposes 58 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read, 10 write, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WorldCat
provider_slug: worldcat
slug: worldcat-agentic-access
source_filename: worldcat-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/worldcat-bibliographic-resources-api-openapi.yml, openapi/worldcat-local-bib-resources-api-openapi.yml,\n  openapi/worldcat-local-holdings-resources-api-openapi.yml, openapi/worldcat-manage-bibliographic-records-api-openapi.yml,\n  openapi/worldcat-manage-institution-api-openapi.yml, openapi/worldcat-manage-local-bibliographic-data-api-openapi.yml,\n  openapi/worldcat-manage-local-holdings-records-api-openapi.yml, openapi/worldcat-member-enabled-collections-api-openapi.yml,\n  openapi/worldcat-member-enabled-providers-api-openapi.yml, openapi/worldcat-member-enabled-title-by-openurl-api-openapi.yml,\n  openapi/worldcat-member-enabled-titles-api-openapi.yml, openapi/worldcat-member-enabled-titles-by-openurl-api-openapi.yml,\n  openapi/worldcat-member-general-holdings-api-openapi.yml, openapi/worldcat-member-shared-print-holdings-api-openapi.yml,\n  openapi/worldcat-retrieve-entity-api-openapi.yml, openapi/worldcat-search-bibliographic-resources-api-openapi.yml,\n\
  \  openapi/worldcat-search-local-holdings-resources-api-openapi.yml, openapi/worldcat-search-member-general-holdings-api-openapi.yml,\n  openapi/worldcat-search-member-shared-print-holdings-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 58\n  by_action_class:\n    connected: 44\n    acting: 14\n  by_consequence:\n    read: 44\n    write: 10\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /worldcat/search/bibs/{oclcNumber}\n  method: get\n  operationId: retrieve-bib\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_bib\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/v2/bibs\n  method: get\n\
  \  operationId: search-bibs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wcapi:view_bib\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/v2/bibs/{oclcNumber}\n  method: get\n  operationId: getWorldcatSearchV2BibsByOclcNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wcapi:view_bib\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/v2/brief-bibs\n  method: get\n  operationId: search-brief-bibs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wcapi:view_brief_bib\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/v2/brief-bibs/{oclcNumber}\n  method: get\n  operationId: retrieve-brief-bib\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wcapi:view_brief_bib\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/v2/brief-bibs/{oclcNumber}/other-editions\n  method: get\n  operationId: retrieve-other-editions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wcapi:view_brief_bib\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/my-local-bib-data/{controlNumber}\n  method: get\n  operationId: retrieve-lbd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_my_local_bib_data\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/my-local-bib-data\n  method: get\n  operationId: search-lbd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_my_local_bib_data\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/v2/my-holdings/{controlNumber}\n\
  \  method: get\n  operationId: retrieve-lhr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wcapi:view_my_holdings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/v2/my-holdings\n  method: get\n  operationId: search-lhr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wcapi:view_my_holdings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/v2/retained-holdings\n  method: get\n  operationId: search-retrained-lhr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wcapi:view_retained_holdings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/manage/bibs/validate/{validationLevel}\n  method: post\n  operationId: validate-a-bib\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   scope:\n    - WorldCatMetadataAPI:manage_bibs\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/manage/bibs/current\n  method: get\n  operationId: get-current-oclc-number\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:manage_bibs\n    - WorldCatMetadataAPI:match_bibs\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/manage/bibs\n  method: post\n  operationId: bib-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_bibs\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /worldcat/manage/bibs/{oclcNumber}\n  method: get\n  operationId: bib-read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - WorldCatMetadataAPI:manage_bibs\n    - WorldCatMetadataAPI:view_marc_bib\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/manage/bibs/{oclcNumber}\n  method: put\n  operationId: bib-replace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_bibs\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /worldcat/manage/bibs/match\n  method: post\n  operationId: match-bib\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_bibs\n    - WorldCatMetadataAPI:match_bibs\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /worldcat/manage/institution/holdings/current\n  method: get\n  operationId: get-current-holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:manage_institution_holdings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/manage/institution/holdings/set\n  method: post\n  operationId: set-a-holding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_institution_holdings\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /worldcat/manage/institution/holdings/unset\n  method: post\n  operationId: unset-a-holding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_institution_holdings\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /worldcat/manage/institution/holdings/{oclcNumber}/set\n  method: post\n  operationId: set-holding-for-one-or-multiple-institutions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_institution_holdings\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /worldcat/manage/institution/holdings/{oclcNumber}/unset\n  method: post\n  operationId: Unset-holding-for-one-or-multiple-institutions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_institution_holdings\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /worldcat/manage/institution/holdings/move\n  method: post\n  operationId: move-holdings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_institution_holdings\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /worldcat/manage/institution/holding-codes\n  method: get\n  operationId: retrieve-holding-codes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:get_holding_codes\n    - WorldCatMetadataAPI:manage_bibs\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/manage/institution-config/branch-shelving-locations\n\
  \  method: get\n  operationId: manage-institution-branch-config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:get_holding_codes\n    - WorldCatMetadataAPI:manage_bibs\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/institution\n  method: get\n  operationId: find-institution-by-identifier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:get_holding_codes\n    - WorldCatMetadataAPI:manage_bibs\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/manage/lbds\n  method: post\n  operationId: lbd-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_institution_lbds\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /worldcat/manage/lbds/{controlNumber}\n  method: get\n  operationId: lbd-read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:manage_institution_lbds\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/manage/lbds/{controlNumber}\n  method: put\n  operationId: lbd-update\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_institution_lbds\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /worldcat/manage/lbds/{controlNumber}\n  method: delete\n  operationId: lbd-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    scope:\n    - WorldCatMetadataAPI:manage_institution_lbds\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /worldcat/manage/lhrs\n  method: post\n  operationId: lhr-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_institution_lhrs\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /worldcat/manage/lhrs/{controlNumber}\n  method: get\n  operationId: lhr-read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:manage_institution_lhrs\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /worldcat/manage/lhrs/{controlNumber}\n  method: put\n  operationId: lhr-update\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_institution_lhrs\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /worldcat/manage/lhrs/{controlNumber}\n  method: delete\n  operationId: lhr-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - WorldCatMetadataAPI:manage_institution_lhrs\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /rest/collections/search\n  method: get\n  operationId: find-kb-collections\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rest/collections/{collection_uid}\n  method: get\n  operationId: read-kb-collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rest/providers/search\n  method: get\n  operationId: find-kb-providers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rest/providers/{provider_ID}\n  method: get\n  operationId: read-kb-provider\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openurl/resolve\n  method: get\n  operationId: find-title-by-openurl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rest/entries/search\n  method: get\n  operationId: find-kb-titles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rest/entries/{entry_uid}\n  method: get\n  operationId: read-kb-title\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openurl/mresolve\n  method: get\n  operationId: find-multiple-titles-by-openurl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/v2/bibs-summary-holdings\n  method: get\n  operationId: find-bib-summary-holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wcapi:view_summary_holdings\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/v2/bibs-holdings\n  method: get\n  operationId: find-bib-holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wcapi:view_institution_holdings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/v2/bibs-detailed-holdings\n  method: get\n  operationId: find-bib-detailed-holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wcapi:view_holdings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/v2/bibs-retained-holdings\n  method: get\n  operationId: find-bib-retained-holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - wcapi:view_retained_holdings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity/{id}\n  method: get\n  operationId: read-entity-data\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - publicEntities:read_brief_entities\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/brief-bibs\n  method: get\n  operationId: search-brief-bibs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_brief_bib\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/brief-bibs/{oclcNumber}\n  method: get\n  operationId: retrieve-brief-bib\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_brief_bib\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/brief-bibs/{oclcNumber}/other-editions\n  method: get\n  operationId: retrieve-other-editions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - WorldCatMetadataAPI:view_brief_bib\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/classification-bibs/{oclcNumber}\n  method: get\n  operationId: get-classifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_brief_bib\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/retained-holdings\n  method: get\n  operationId: search-retrained-lhr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_retained_holdings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/my-holdings/{controlNumber}\n  method: get\n  operationId: retrieve-lhr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_my_holdings\n    - WorldCatMetadataAPI:view_my_holdings_private_notes\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/my-holdings\n  method: get\n  operationId: search-lhr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_my_holdings\n    - WorldCatMetadataAPI:view_my_holdings_private_notes\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/browse/my-holdings\n  method: get\n  operationId: browse-lhr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_my_holdings\n    - WorldCatMetadataAPI:view_my_holdings_private_notes\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/bibs-summary-holdings\n  method: get\n  operationId: find-bib-summary-holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_summary_holdings\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/summary-holdings\n  method: get\n  operationId: find-holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_summary_holdings\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /worldcat/search/bibs-retained-holdings\n  method: get\n  operationId: find-bib-retained-holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - WorldCatMetadataAPI:view_retained_holdings\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/worldcat/agentic-access/worldcat-agentic-access.yml
summary_line: 58 operations · 14 acting · 4 human-in-the-loop
tags:
- Library
- Bibliographic Records
- WorldCat
- OCLC
- Cataloging
- Metadata
- Discovery
- Books
- Media
- Linked Data
---
