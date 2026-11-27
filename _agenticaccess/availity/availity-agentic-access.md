---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 23
api_specs:
- filename: availity-auth-attachments-api-openapi.yml
  format: yaml
  label: availity Auth Attachments API
  slug: availity-auth-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-auth-attachments-api-openapi.yml
- filename: availity-claim-attachments-api-openapi.yml
  format: yaml
  label: availity Claim Attachments API
  slug: availity-claim-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-claim-attachments-api-openapi.yml
- filename: availity-claim-status-api-openapi.yml
  format: yaml
  label: availity Claim Status API
  slug: availity-claim-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-claim-status-api-openapi.yml
- filename: availity-eligibility-api-openapi.yml
  format: yaml
  label: availity Eligibility API
  slug: availity-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-eligibility-api-openapi.yml
- filename: availity-enhanced-claim-status-api-openapi.yml
  format: yaml
  label: availity Enhanced Claim Status API
  slug: availity-enhanced-claim-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-enhanced-claim-status-api-openapi.yml
- filename: availity-is-auth-required-api-openapi.yml
  format: yaml
  label: availity Is Auth Required API
  slug: availity-is-auth-required-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-is-auth-required-api-openapi.yml
- filename: availity-service-reviews-api-openapi.yml
  format: yaml
  label: availity Service Reviews API
  slug: availity-service-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-service-reviews-api-openapi.yml
- filename: availity-availity-payer-list-api-openapi.yml
  format: yaml
  label: Availity Availity Payer List API
  slug: availity-availity-payer-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-availity-payer-list-api-openapi.yml
- filename: availity-claim-statuses-api-openapi.yml
  format: yaml
  label: Availity Claim Statuses API
  slug: availity-claim-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-claim-statuses-api-openapi.yml
- filename: availity-configurations-api-openapi.yml
  format: yaml
  label: Availity Configurations API
  slug: availity-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-configurations-api-openapi.yml
- filename: availity-coverages-api-openapi.yml
  format: yaml
  label: Availity Coverages API
  slug: availity-coverages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-coverages-api-openapi.yml
- filename: availity-dental-claims-api-openapi.yml
  format: yaml
  label: Availity Dental Claims API
  slug: availity-dental-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-dental-claims-api-openapi.yml
- filename: availity-dfs-api-openapi.yml
  format: yaml
  label: Availity Dfs API
  slug: availity-dfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-dfs-api-openapi.yml
- filename: availity-institutional-claims-api-openapi.yml
  format: yaml
  label: Availity Institutional Claims API
  slug: availity-institutional-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-institutional-claims-api-openapi.yml
- filename: availity-patient-cost-estimator-2-0-0-professional-api-openapi.yml
  format: yaml
  label: Availity Patient Cost Estimator 2.0.0 Professional API
  slug: availity-patient-cost-estimator-2-0-0-professional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-patient-cost-estimator-2-0-0-professional-api-openapi.yml
- filename: availity-professional-claims-api-openapi.yml
  format: yaml
  label: Availity Professional Claims API
  slug: availity-professional-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/availity/openapi/availity-professional-claims-api-openapi.yml
consequence_counts:
  read: 23
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Availity Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'Availity exposes 41 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 18 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Availity
provider_slug: availity
slug: availity-agentic-access
source_filename: availity-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/availity-auth-attachments-api-openapi.yml, openapi/availity-availity-payer-list-api-openapi.yml,\n  openapi/availity-claim-attachments-api-openapi.yml, openapi/availity-claim-status-api-openapi.yml,\n  openapi/availity-claim-statuses-api-openapi.yml, openapi/availity-configurations-api-openapi.yml,\n  openapi/availity-coverages-api-openapi.yml, openapi/availity-dental-claims-api-openapi.yml,\n  openapi/availity-dfs-api-openapi.yml, openapi/availity-eligibility-api-openapi.yml, openapi/availity-enhanced-claim-status-api-openapi.yml,\n  openapi/availity-institutional-claims-api-openapi.yml, openapi/availity-is-auth-required-api-openapi.yml,\n  openapi/availity-patient-cost-estimator-2-0-0-professional-api-openapi.yml, openapi/availity-professional-claims-api-openapi.yml,\n  openapi/availity-service-reviews-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n\
  \  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    acting: 18\n    connected: 23\n  by_consequence:\n    write: 18\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /value-adds/v2/attachments\n  method: post\n  operationId: submitAuthAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /value-adds/v2/attachments/{id}\n  method: get\n  operationId: getAttachmentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /availity-payer-list\n  method: get\n  operationId:\
  \ getCustomPayerList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hipaa\n- path: /availity/intelligent-payer-network/v1/claim-attachments\n  method: post\n  operationId: submitClaimAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /availity/intelligent-payer-network/v1/claim-attachments/{id}\n  method: get\n  operationId: getClaimAttachmentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /availity/intelligent-payer-network/v1/claim-statuses\n  method: post\n  operationId: createClaimStatusInquiry\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /availity/intelligent-payer-network/v1/claim-statuses\n  method: get\n  operationId: listClaimStatusInquiries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claim-statuses\n  method: post\n  operationId: findClaimStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hipaa\n- path: /claim-statuses/{id}\n  method: delete\n  operationId: deleteClaimStatusesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - hipaa\n- path: /claim-statuses/{id}\n  method: get\n  operationId: getClaimStatusById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hipaa\n- path: /configurations\n  method: get\n  operationId: findConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hipaa\n- path: /coverages\n  method: post\n  operationId: createCoverage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n \
  \   scope:\n    - hipaa\n- path: /coverages/{id}\n  method: delete\n  operationId: deleteCoverageById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - hipaa\n- path: /coverages/{id}\n  method: get\n  operationId: getCoverageById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hipaa\n- path: /dental-claims\n  method: post\n  operationId: createDentalClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  \    scope:\n    - hipaa\n- path: /dental-claims/{id}\n  method: get\n  operationId: getDentalClaim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hipaa\n- path: /dfs/{id}\n  method: get\n  operationId: download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hipaa\n- path: /availity/intelligent-payer-network/v1/eligibilities\n  method: post\n  operationId: checkEligibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /availity/intelligent-payer-network/v1/eligibilities\n  method: get\n  operationId: listEligibilities\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /availity/intelligent-payer-network/v1/eligibilities/{id}\n  method: get\n  operationId: getEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /availity/intelligent-payer-network/v1/payers\n  method: get\n  operationId: listPayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clmsmgmt/claim-status/claim-status/v1/status/searchBy276\n  method: post\n  operationId: searchClaimBy276\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clmsmgmt/claim-status/claim-status/v1/status/searchBy276\n  method: get\n  operationId:\
  \ pollSearchBy276\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clmsmgmt/claim-status/claim-status/v1/status/summarySearch\n  method: post\n  operationId: summarySearchClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clmsmgmt/claim-status/claim-status/v1/status/detailSearch\n  method: post\n  operationId: detailSearchClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /institutional-claims\n  method: post\n\
  \  operationId: createInstitutionalClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - hipaa\n- path: /institutional-claims/{id}\n  method: get\n  operationId: getInstitutionalClaim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hipaa\n- path: /value-adds/v1/isauthrequired\n  method: post\n  operationId: checkIsAuthRequired\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /value-adds/v1/isauthrequired/{id}\n\
  \  method: get\n  operationId: getIsAuthRequiredResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: post\n  operationId: submitProfPredetermination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - hipaa\n- path: /{id}\n  method: get\n  operationId: getProfessionalClaim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hipaa\n- path: /professional-claims\n  method: post\n  operationId: createProfessionalClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - hipaa\n- path: /professional-claims/{id}\n  method: get\n  operationId: getProfessionalClaim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hipaa\n- path: /service-reviews\n  method: get\n  operationId: findServiceReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - hipaa\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /service-reviews\n  method: post\n  operationId: createServiceReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - hipaa\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /service-reviews\n  method: put\n  operationId: updateServiceReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - hipaa\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /service-reviews/{id}\n  method: delete\n  operationId: voidServiceReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - hipaa\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /service-reviews/{id}\n  method: get\n  operationId: getServiceReviewById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    scope:\n    - hipaa\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /availity/intelligent-payer-network/v1/service-reviews\n  method: post\n  operationId: postAvailityIntelligentPayerNetworkV1ServiceReviews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /availity/intelligent-payer-network/v1/service-reviews\n  method: get\n  operationId: listServiceReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /availity/intelligent-payer-network/v1/service-reviews/{id}\n  method: get\n  operationId: getServiceReview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/availity/agentic-access/availity-agentic-access.yml
summary_line: 41 operations · 18 acting
tags:
- Healthcare
- Clearinghouse
- HIPAA
- X12 EDI
- Eligibility
- Claims
- Prior Authorization
- Revenue Cycle Management
- Payers
- Price Transparency
- Health Insurance
---
