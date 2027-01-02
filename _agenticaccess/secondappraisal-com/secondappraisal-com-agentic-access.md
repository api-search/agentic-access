---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 19
api_specs:
- filename: secondappraisal-com-analytics-api-openapi.yml
  format: yaml
  label: Second Appraisal Analytics API
  slug: secondappraisal-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondappraisal-com/openapi/secondappraisal-com-analytics-api-openapi.yml
- filename: secondappraisal-com-credentials-api-openapi.yml
  format: yaml
  label: Second Appraisal Credentials API
  slug: secondappraisal-com-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondappraisal-com/openapi/secondappraisal-com-credentials-api-openapi.yml
- filename: secondappraisal-com-document-api-openapi.yml
  format: yaml
  label: Second Appraisal Document API
  slug: secondappraisal-com-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondappraisal-com/openapi/secondappraisal-com-document-api-openapi.yml
- filename: secondappraisal-com-events-api-openapi.yml
  format: yaml
  label: Second Appraisal Events API
  slug: secondappraisal-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondappraisal-com/openapi/secondappraisal-com-events-api-openapi.yml
- filename: secondappraisal-com-plans-api-openapi.yml
  format: yaml
  label: Second Appraisal Plans API
  slug: secondappraisal-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondappraisal-com/openapi/secondappraisal-com-plans-api-openapi.yml
- filename: secondappraisal-com-referrals-api-openapi.yml
  format: yaml
  label: Second Appraisal Referrals API
  slug: secondappraisal-com-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondappraisal-com/openapi/secondappraisal-com-referrals-api-openapi.yml
consequence_counts:
  read: 19
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Second Appraisal Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 35
overview: 'Second Appraisal exposes 35 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Second Appraisal
provider_slug: secondappraisal-com
slug: secondappraisal-com-agentic-access
source_filename: secondappraisal-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/secondappraisal-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    acting: 16\n    connected: 19\n  by_consequence:\n    write: 16\n    read: 19\n  human_in_the_loop_required: 0\noperations:\n- path: /api/gap/v1/referrals\n  method: post\n  operationId: createReferral\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/referrals\n  method: get\n  operationId: listReferrals\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/referrals/{id}\n  method: get\n  operationId: getReferral\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/referrals/{id}\n  method: patch\n  operationId: updateReferral\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/referrals/bulk\n  method: post\n  operationId: bulkCreateReferrals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/referrals/{id}/simulate\n  method: post\n  operationId: simulateReferral\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/referrals/{id}/attest\n  method: post\n  operationId: attestReferral\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/referrals/disclosure-preview\n  method: post\n  operationId: previewReferralDisclosure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/analytics\n  method: get\n  operationId: getAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/program-report\n  method: get\n  operationId: getProgramReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/plans/enrollments\n  method: post\n  operationId: createPlanEnrollment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/plans/enrollments\n  method: get\n  operationId: listPlanEnrollments\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/plans/enrollments/{id}\n  method: get\n  operationId: getPlanEnrollment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/plans/enrollments/{id}\n  method: patch\n  operationId: updatePlanEnrollment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/plans/enrollments/bulk\n  method: post\n  operationId: bulkCreatePlanEnrollments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/plans/roster-sync\n  method: post\n  operationId: syncPlanRoster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/plans/roster-sync/sessions\n  method: post\n  operationId: openPlanRosterSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/plans/roster-sync/sessions/{id}/chunks\n  method: post\n  operationId: addPlanRosterSessionChunk\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/plans/roster-sync/sessions/{id}/commit\n  method: post\n  operationId: commitPlanRosterSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/plans/roster-sync/sessions/{id}/abort\n  method: post\n  operationId: abortPlanRosterSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/gap/v1/plans/roster-sync/sessions/{id}\n  method: get\n  operationId: getPlanRosterSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/plans/loss-notices\n  method: post\n  operationId: recordPlanLossNotice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/plans/loss-notices\n  method: get\n  operationId: listPlanLossNotices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/plans/redemptions\n  method: get\n  operationId: listPlanRedemptions\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/plans/statements\n  method: get\n  operationId: listPlanStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/plans/statements/{id}/lines\n  method: get\n  operationId: listPlanStatementLines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/openapi\n  method: get\n  operationId: getOpenApiDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/gap/v1/openapi.json\n  method: get\n  operationId: getOpenApiDocumentJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/credentials/{id}/verify\n  method: post\n  operationId: verifyCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/signature-check\n  method: post\n  operationId: checkSignature\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/gap/v1/review-status/lookup\n  method: post\n  operationId: lookupReviewStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/referrals/{id}/review-record\n  method: get\n  operationId: getReferralReviewRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gap/v1/audit\n  method: get\n  operationId: listAuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/secondappraisal-com/agentic-access/secondappraisal-com-agentic-access.yml
summary_line: 35 operations · 16 acting
tags:
- Insurance
- Vehicle Appraisal
- Auto Claims
- Financial Services
- United States
---
