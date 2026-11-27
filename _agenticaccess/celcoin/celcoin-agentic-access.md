---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 14
api_specs:
- filename: celcoin-annotationcompetencecalendar-api-openapi.yml
  format: yaml
  label: Celcoin AnnotationCompetenceCalendar API
  slug: celcoin-annotationcompetencecalendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-annotationcompetencecalendar-api-openapi.yml
- filename: celcoin-bankcorrespondentagent-api-openapi.yml
  format: yaml
  label: Celcoin BankCorrespondentAgent API
  slug: celcoin-bankcorrespondentagent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-bankcorrespondentagent-api-openapi.yml
- filename: celcoin-consignee-api-openapi.yml
  format: yaml
  label: Celcoin Consignee API
  slug: celcoin-consignee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-consignee-api-openapi.yml
- filename: celcoin-files-api-openapi.yml
  format: yaml
  label: Celcoin Files API
  slug: celcoin-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-files-api-openapi.yml
- filename: celcoin-guarantee-api-openapi.yml
  format: yaml
  label: Celcoin Guarantee API
  slug: celcoin-guarantee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-guarantee-api-openapi.yml
- filename: celcoin-legacyguarantee-api-openapi.yml
  format: yaml
  label: Celcoin LegacyGuarantee API
  slug: celcoin-legacyguarantee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-legacyguarantee-api-openapi.yml
- filename: celcoin-legalperson-api-openapi.yml
  format: yaml
  label: Celcoin LegalPerson API
  slug: celcoin-legalperson-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-legalperson-api-openapi.yml
- filename: celcoin-naturalperson-api-openapi.yml
  format: yaml
  label: Celcoin NaturalPerson API
  slug: celcoin-naturalperson-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-naturalperson-api-openapi.yml
- filename: celcoin-proposal-api-openapi.yml
  format: yaml
  label: Celcoin Proposal API
  slug: celcoin-proposal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-proposal-api-openapi.yml
- filename: celcoin-settlement-api-openapi.yml
  format: yaml
  label: Celcoin Settlement API
  slug: celcoin-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-settlement-api-openapi.yml
- filename: celcoin-taggingjourney-api-openapi.yml
  format: yaml
  label: Celcoin TaggingJourney API
  slug: celcoin-taggingjourney-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-taggingjourney-api-openapi.yml
- filename: celcoin-outstanding-balance-api-openapi.yml
  format: yaml
  label: Celcoin Outstanding Balance API
  slug: celcoin-outstanding-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celcoin/openapi/celcoin-outstanding-balance-api-openapi.yml
consequence_counts:
  physical: 3
  read: 14
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Celcoin Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /guarantee/contract
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /outstanding-balance/report-payment/{outstandingBalancePaymentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /outstanding-balance/settled-purchase/{outstandingBalancetInformedId}
operation_count: 45
overview: 'Celcoin exposes 45 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 28 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Celcoin
provider_slug: celcoin
slug: celcoin-agentic-access
source_filename: celcoin-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/celcoin-annotationcompetencecalendar-api-openapi.yml, openapi/celcoin-bankcorrespondentagent-api-openapi.yml,\n  openapi/celcoin-consignee-api-openapi.yml, openapi/celcoin-files-api-openapi.yml, openapi/celcoin-guarantee-api-openapi.yml,\n  openapi/celcoin-legacyguarantee-api-openapi.yml, openapi/celcoin-legalperson-api-openapi.yml,\n  openapi/celcoin-naturalperson-api-openapi.yml, openapi/celcoin-outstanding-balance-api-openapi.yml,\n  openapi/celcoin-proposal-api-openapi.yml, openapi/celcoin-settlement-api-openapi.yml, openapi/celcoin-taggingjourney-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 45\n  by_action_class:\n    connected: 14\n    acting: 31\n  by_consequence:\n\
  \    read: 14\n    write: 28\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /annotation-competence-calendar\n  method: get\n  operationId: getAnnotationCompetenceCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /correspAgent\n  method: post\n  operationId: postCorrespAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /correspAgent\n  method: get\n  operationId: getCorrespAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bankcorrespondentagent/{correspAgentId}\n  method: put\n  operationId: putBankcorrespondentagentByCorrespAgentId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bankcorrespondentagent/{correspAgentId}\n  method: delete\n  operationId: deleteBankcorrespondentagentByCorrespAgentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /consignee\n  method: post\n  operationId: postConsignee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /consignee\n  method: put\n  operationId: putConsignee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /consignee\n  method: get\n  operationId: getConsignee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /consignee\n  method: delete\n  operationId: deleteConsignee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /onboarding-proposal/files\n  method: get\n  operationId: getOnboardingProposalFiles\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guarantee/get-links\n  method: get\n  operationId: getGuaranteeGetLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guarantee/get-data\n  method: get\n  operationId: getGuaranteeGetData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guarantee\n  method: post\n  operationId: postGuarantee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/anticipation\n  method: post\n  operationId:\
  \ postGuaranteeAnticipation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/{annotationId}\n  method: patch\n  operationId: patchGuaranteeByAnnotationId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/{annotationId}\n  method: delete\n  operationId: deleteGuaranteeByAnnotationId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/contract\n  method: post\n  operationId: postGuaranteeContract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/{actionType}/{annotationId}\n  method: get\n  operationId: getGuaranteeByActionTypeByAnnotationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guarantee/authorization-data\n  method: post\n  operationId: postGuaranteeAuthorizationData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/annotation\n  method: get\n  operationId: getGuaranteeAnnotation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guarantee/{annotationId}/revert-refinancing\n  method: delete\n  operationId: deleteGuaranteeByAnnotationIdRevertRefinancing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/{annotationId}/reactivate\n  method: put\n  operationId: putGuaranteeByAnnotationIdReactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/{annotationId}/suspend\n  method: put\n  operationId: putGuaranteeByAnnotationIdSuspend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/anticipation/cancel\n  method: post\n  operationId: postGuaranteeAnticipationCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/{annotationId}/cancel-processing\n  method: put\n  operationId:\
  \ putGuaranteeByAnnotationIdCancelProcessing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/change-ownership\n  method: post\n  operationId: postGuaranteeChangeOwnership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/list-annotations\n  method: get\n  operationId: getGuaranteeListAnnotations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guarantee/{annotationId}/change-portability-identifier\n\
  \  method: patch\n  operationId: patchGuaranteeByAnnotationIdChangePortabilityIdentifier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/{annotationId}/change-portability-owner\n  method: patch\n  operationId: patchGuaranteeByAnnotationIdChangePortabilityOwner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/guarantee-portability\n  method: put\n  operationId: putGuaranteeGuaranteePortability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /guarantee/list-balance-check\n  method: get\n  operationId: getGuaranteeListBalanceCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guarantee/list-payment-notes\n  method: get\n  operationId: getGuaranteeListPaymentNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /guarantee/renegotiation-legacy\n  method: post\n  operationId: postGuaranteeRenegotiationLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /onboarding-proposal/legal-person\n  method: post\n  operationId: postOnboardingProposalLegalPerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /onboarding-proposal/natural-person\n  method: post\n  operationId: postOnboardingProposalNaturalPerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /onboarding-proposal/account/{account}/natural-person\n  method: put\n  operationId: putOnboardingProposalAccountByAccountNaturalPerson\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outstanding-balance/inform\n  method: post\n  operationId: postOutstandingBalanceInform\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outstanding-balance/reject\n  method: post\n  operationId: postOutstandingBalanceReject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outstanding-balance/settled-purchase/{outstandingBalancetInformedId}\n\
  \  method: post\n  operationId: postOutstandingBalanceSettledPurchaseByOutstandingBalancetInformedId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outstanding-balance/report-payment/{outstandingBalancePaymentId}\n  method: post\n  operationId: postOutstandingBalanceReportPaymentByOutstandingBalancePaymentId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proposal/linked-request\n  method: post\n  operationId:\
  \ postProposalLinkedRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /onboarding-proposal\n  method: get\n  operationId: getOnboardingProposal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settlement\n  method: post\n  operationId: postSettlement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settlement/{id}\n  method: get\n  operationId: getSettlementById\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /onboarding-proposal/tagging-journey\n  method: get\n  operationId: getOnboardingProposalTaggingJourney\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/celcoin/agentic-access/celcoin-agentic-access.yml
summary_line: 45 operations · 31 acting
tags:
- Banking as a Service
- Pix
- Boleto
- TED
- Bill Payments
- Prepaid Cards
- Digital Accounts
- Open Banking
- Open Finance
- Credit
- Fintech
- Brazil
- Financial Infrastructure
---
