---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 42
api_specs:
- filename: karmacheck-authentication-api-openapi.yml
  format: yaml
  label: KarmaCheck Authentication API
  slug: karmacheck-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-authentication-api-openapi.yml
- filename: karmacheck-candidate-onboarding-api-openapi.yml
  format: yaml
  label: KarmaCheck Candidate onboarding API
  slug: karmacheck-candidate-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-candidate-onboarding-api-openapi.yml
- filename: karmacheck-case-api-openapi.yml
  format: yaml
  label: KarmaCheck Case API
  slug: karmacheck-case-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-case-api-openapi.yml
- filename: karmacheck-cases-api-openapi.yml
  format: yaml
  label: KarmaCheck Cases API
  slug: karmacheck-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-cases-api-openapi.yml
- filename: karmacheck-packages-api-openapi.yml
  format: yaml
  label: KarmaCheck Packages API
  slug: karmacheck-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-packages-api-openapi.yml
- filename: karmacheck-secure-documents-api-openapi.yml
  format: yaml
  label: KarmaCheck Secure documents API
  slug: karmacheck-secure-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-secure-documents-api-openapi.yml
- filename: karmacheck-services-api-openapi.yml
  format: yaml
  label: KarmaCheck Services API
  slug: karmacheck-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-services-api-openapi.yml
- filename: karmacheck-users-api-openapi.yml
  format: yaml
  label: KarmaCheck Users API
  slug: karmacheck-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-users-api-openapi.yml
- filename: karmacheck-verification-book-api-openapi.yml
  format: yaml
  label: KarmaCheck Verification Book API
  slug: karmacheck-verification-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-verification-book-api-openapi.yml
consequence_counts:
  physical: 1
  read: 42
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KarmaCheck Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /case/id/{caseId}/add/services
operation_count: 69
overview: 'KarmaCheck exposes 69 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read, 26 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KarmaCheck
provider_slug: karmacheck
slug: karmacheck-agentic-access
source_filename: karmacheck-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/karmacheck-authentication-api-openapi.yml, openapi/karmacheck-candidate-onboarding-api-openapi.yml,\n  openapi/karmacheck-case-api-openapi.yml, openapi/karmacheck-cases-api-openapi.yml, openapi/karmacheck-packages-api-openapi.yml,\n  openapi/karmacheck-secure-documents-api-openapi.yml, openapi/karmacheck-services-api-openapi.yml,\n  openapi/karmacheck-users-api-openapi.yml, openapi/karmacheck-verification-book-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 69\n  by_action_class:\n    acting: 27\n    connected: 42\n  by_consequence:\n    write: 26\n    read: 42\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/api\n  method: post\n  operationId:\
  \ post-auth-api\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/canadadisclosure/{language}\n  method: post\n  operationId: post-case-id-caseId-canadadisclosure-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/canadadisclosure/{language}\n  method: get\n  operationId: get-case-id-caseId-canadadisclosure-language\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/customdisclosure/{language}\n\
  \  method: post\n  operationId: post-case-id-caseId-customdisclosure-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/customdisclosure/{language}\n  method: get\n  operationId: get-case-id-caseId-customdisclosure-language\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/esig/{language}\n  method: post\n  operationId: post-case-id-caseId-esig-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /case/id/{caseId}/esig/{language}\n  method: get\n  operationId: get-case-id-caseId-esig-language\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/fcra/{language}\n  method: post\n  operationId: post-case-id-caseId-fcra-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/fcra/{language}\n  method: get\n  operationId: get-case-id-caseId-fcra-language\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/intldisclosure/{language}\n  method: post\n  operationId: post-case-id-caseId-intldisclosure-language\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/intldisclosure/{language}\n  method: get\n  operationId: get-case-id-caseId-intldisclosure-language\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/{disclosureType}/{language}\n  method: put\n  operationId: put-case-id-caseId-disclosureType-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/{disclosureType}/{language}\n\
  \  method: post\n  operationId: post-case-id-caseId-disclosureType-language\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invitation/candidate/create\n  method: post\n  operationId: post-invitation-candidate-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /testimony/create/case/id/{caseId}\n  method: post\n  operationId: post-testimony-create-case-id-caseId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /testimony/id/{testimonyId}/detach/case/id/{caseId}\n  method: delete\n  operationId: delete-testimony-id-testimonyId-detach-case-id-caseId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /candidate/invitation/token/{invitationToken}\n  method: get\n  operationId: get-candidate-invitation-token-invitationToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /candidate/countries\n  method: get\n  operationId: get-candidate-countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /invitation/case/{caseId}\n  method: get\n  operationId: get-invitation-case-caseId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/legal/status/{legalType}\n  method: get\n  operationId: get-case-id-caseId-legal-status-legalType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/candidate/id/{candidateId}/url\n  method: get\n  operationId: get-case-id-caseid-candidate-id-candidateId-url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /candidate/secureimage/id/{secureImageId}\n  method: get\n  operationId: get-candidate-secureimage-id-secureImageId\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /testimony/case/{caseId}\n  method: get\n  operationId: get-testimony-case-caseId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/action/refreshinvite\n  method: put\n  operationId: put-case-id-caseId-action-refreshinvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/action/resendinvite\n  method: post\n  operationId: post-case-id-caseId-action-resendinvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /candidate/id/{candidateId}/update/case/id/{caseId}\n  method: post\n  operationId: post-candidate-id-candidateId-update-case-id-caseId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /testimony/id/{testimonyId}/update/case/id/{caseId}\n  method: post\n  operationId: post-testimony-id-testimonyId-update-case-id-caseId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/cancel\n\
  \  method: post\n  operationId: post-case-id-caseId-cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/services/cancel\n  method: post\n  operationId: post-case-id-caseId-service-cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/add/services\n  method: post\n  operationId: post-case-id-caseId-add-services\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/archive/{caseId}\n  method: post\n  operationId: post-case-archive-caseId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/action/beginprocessing\n  method: put\n  operationId: put-case-id-caseId-action-beginprocessing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/data/id/{caseDataId}/search/id/{searchId}/cancel\n  method:\
  \ post\n  operationId: post-case-data-id-caseDataId-search-id-searchId-cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/create\n  method: post\n  operationId: post-case-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/data/{serviceId}/pdf/download\n  method: get\n  operationId: get-case-id-caseId-data-serviceId-pdf-download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/preadverse/{type}/pdf/download\n\
  \  method: get\n  operationId: get-case-id-caseId-preadverse-type-pdf-download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jurisdiction/find/all\n  method: post\n  operationId: post-jurisdiction-find-all\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/list\n  method: get\n  operationId: get-case-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/list/all\n  method: get\n  operationId: get-case-list-all\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/services\n  method: get\n  operationId: get-case-id-caseId-services\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /candidate/info/case/id/{caseId}\n  method: get\n  operationId: get-candidate-info-case-id-caseId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /config/case/id/{caseId}\n  method: get\n  operationId: get-config-case-id-caseId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/data/{serviceTypeId}\n  method: get\n  operationId: get-case-id-caseid-data-servicetypeid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}\n  method: get\n  operationId: get-case-id-caseid\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/report/pdf/download/url\n  method: post\n  operationId: post-caseid-caseId-report-pdf-download-url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/report/pdf/download/url\n  method: get\n  operationId: get-caseid-caseId-report-pdf-download-url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/data/{serviceId}/pdf\n  method: get\n  operationId: get-case-id-caseId-data-serviceId-pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/preadverse/{type}/pdf\n  method: get\n  operationId: get-case-id-caseId-preadverse-type-pdf\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/services/{serviceType}\n  method: get\n  operationId: get-case-id-caseId-services-serviceType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /case/id/{caseId}/action/place\n  method: put\n  operationId: put-case-id-caseId-action-place\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/id/{caseId}/action/preadverse\n  method: post\n  operationId: post-case-id-caseId-action-preadverse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /case/unarchive/{caseId}\n  method: post\n  operationId: post-case-unarchive-caseId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /package/id/{packageId}/services\n  method: get\n  operationId: get-package-id-packageId-services\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /package/min/list\n  method: get\n  operationId: get-package-min-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /package/min/id/{packageId}\n  method: get\n  operationId: get-package-min-id-packageid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /package/id/{packageId}/services/{serviceType}\n  method: get\n  operationId: get-package-id-packageId-services-serviceType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document/secure/create\n  method: post\n  operationId: post-document-secure-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /document/secure/upload\n  method: post\n  operationId: post-document-secure-upload\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /document/secure/id/{secureDocumentId}/download/url\n  method: get\n  operationId: get-document-secure-id-secureDocumentId-download-url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document/secure/list/case/id/{caseId}\n  method: get\n  operationId: get-document-secure-list-case-id-caseId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document/secure/mimetypes\n  method: get\n  operationId: get-document-secure-mimetypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document/secure/type/list\n  method: get\n  operationId: get-document-secure-type-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /service/cplc/list/all\n  method: get\n  operationId: get-service-cplc-list-filter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /service/cplc/id/{cplcId}\n  method: get\n  operationId: get-service-cplc-id-cplcId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /service/cplc/case/id/{caseId}\n  method: get\n  operationId: get-service-cplc-case-id-caseId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /service/cplc/list\n  method: get\n  operationId: get-service-cplc-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/mask/list\n  method: get\n  operationId: get-shipment-mask-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/user/list\n  method: get\n  operationId: get-company-user-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vbook/search\n  method: post\n  operationId: post-vbook-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/karmacheck/agentic-access/karmacheck-agentic-access.yml
summary_line: 69 operations · 27 acting
tags:
- Background Checks
- Employment Screening
- Identity Verification
- Credential Verification
- Motor Vehicle Records
- Occupational Health Screening
- Drug Screening
- Human Resources
- Staffing
- Healthcare
- Compliance
- FCRA
- Adjudication
- Webhook
- MCP Server
- Agent-Native
---
