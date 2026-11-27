---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 20
api_specs:
- filename: dub-analytics-api-openapi.yml
  format: yaml
  label: Dub Analytics API
  slug: dub-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-analytics-api-openapi.yml
- filename: dub-bounties-api-openapi.yml
  format: yaml
  label: Dub Bounties API
  slug: dub-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-bounties-api-openapi.yml
- filename: dub-commissions-api-openapi.yml
  format: yaml
  label: Dub Commissions API
  slug: dub-commissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-commissions-api-openapi.yml
- filename: dub-customers-api-openapi.yml
  format: yaml
  label: Dub Customers API
  slug: dub-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-customers-api-openapi.yml
- filename: dub-domains-api-openapi.yml
  format: yaml
  label: Dub Domains API
  slug: dub-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-domains-api-openapi.yml
- filename: dub-embed-tokens-api-openapi.yml
  format: yaml
  label: Dub Embed Tokens API
  slug: dub-embed-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-embed-tokens-api-openapi.yml
- filename: dub-events-api-openapi.yml
  format: yaml
  label: Dub Events API
  slug: dub-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-events-api-openapi.yml
- filename: dub-folders-api-openapi.yml
  format: yaml
  label: Dub Folders API
  slug: dub-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-folders-api-openapi.yml
- filename: dub-links-api-openapi.yml
  format: yaml
  label: Dub Links API
  slug: dub-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-links-api-openapi.yml
- filename: dub-partners-api-openapi.yml
  format: yaml
  label: Dub Partners API
  slug: dub-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-partners-api-openapi.yml
- filename: dub-payouts-api-openapi.yml
  format: yaml
  label: Dub Payouts API
  slug: dub-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-payouts-api-openapi.yml
- filename: dub-qr-codes-api-openapi.yml
  format: yaml
  label: Dub QR Codes API
  slug: dub-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-qr-codes-api-openapi.yml
- filename: dub-tags-api-openapi.yml
  format: yaml
  label: Dub Tags API
  slug: dub-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-tags-api-openapi.yml
- filename: dub-track-api-openapi.yml
  format: yaml
  label: Dub Track API
  slug: dub-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-track-api-openapi.yml
- filename: dub-discount-codes-api-openapi.yml
  format: yaml
  label: Dub Discount Codes API
  slug: dub-discount-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-discount-codes-api-openapi.yml
- filename: dub-program-applications-api-openapi.yml
  format: yaml
  label: Dub Program Applications API
  slug: dub-program-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-program-applications-api-openapi.yml
consequence_counts:
  read: 20
  write: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dub Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 57
overview: 'Dub exposes 57 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 37 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dub
provider_slug: dub
slug: dub-agentic-access
source_filename: dub-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/dub-analytics-api-openapi.yml, openapi/dub-bounties-api-openapi.yml, openapi/dub-commissions-api-openapi.yml,\n  openapi/dub-customers-api-openapi.yml, openapi/dub-discount-codes-api-openapi.yml, openapi/dub-domains-api-openapi.yml,\n  openapi/dub-embed-tokens-api-openapi.yml, openapi/dub-events-api-openapi.yml, openapi/dub-folders-api-openapi.yml,\n  openapi/dub-links-api-openapi.yml, openapi/dub-partners-api-openapi.yml, openapi/dub-payouts-api-openapi.yml,\n  openapi/dub-program-applications-api-openapi.yml, openapi/dub-qr-codes-api-openapi.yml, openapi/dub-tags-api-openapi.yml,\n  openapi/dub-track-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 57\n  by_action_class:\n\
  \    connected: 20\n    acting: 37\n  by_consequence:\n    read: 20\n    write: 37\n  human_in_the_loop_required: 0\noperations:\n- path: /analytics\n  method: get\n  operationId: retrieveAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bounties/{bountyId}/submissions\n  method: get\n  operationId: listBountySubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bounties/{bountyId}/submissions/{submissionId}/approve\n  method: post\n  operationId: approveBountySubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bounties/{bountyId}/submissions/{submissionId}/reject\n\
  \  method: post\n  operationId: rejectBountySubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /commissions\n  method: post\n  operationId: createCommission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /commissions\n  method: get\n  operationId: listCommissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /commissions/{id}\n  method: patch\n  operationId: updateCommission\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /commissions/bulk\n  method: patch\n  operationId: bulkUpdateCommissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers\n  method: get\n  operationId: getCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{id}\n  method: get\n  operationId: getCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /customers/{id}\n  method: patch\n  operationId: updateCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{id}\n  method: delete\n  operationId: deleteCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /discount-codes\n  method: get\n  operationId: listDiscountCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /discount-codes\n  method: post\n  operationId:\
  \ createDiscountCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /discount-codes/{idOrCode}\n  method: delete\n  operationId: deleteDiscountCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains\n  method: post\n  operationId: createDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/{slug}\n  method: patch\n  operationId: updateDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{slug}\n  method: delete\n  operationId: deleteDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/register\n  method: post\n  operationId: registerDomain\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/status\n  method: get\n  operationId: checkDomainStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/embed/referrals\n  method: post\n  operationId: createReferralsEmbedToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders\n  method: post\n  operationId: createFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders\n  method: get\n  operationId: listFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folders/{id}\n  method: patch\n  operationId: updateFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders/{id}\n  method: delete\n  operationId:\
  \ deleteFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links\n  method: post\n  operationId: createLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links\n  method: get\n  operationId: getLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /links/count\n  method: get\n  operationId: getLinksCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /links/info\n  method: get\n  operationId: getLinkInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /links/{linkId}\n  method: patch\n  operationId: updateLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/{linkId}\n  method: delete\n  operationId: deleteLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/bulk\n  method: post\n  operationId: bulkCreateLinks\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/bulk\n  method: patch\n  operationId: bulkUpdateLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/bulk\n  method: delete\n  operationId: bulkDeleteLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/upsert\n  method:\
  \ put\n  operationId: upsertLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners\n  method: post\n  operationId: createPartner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners\n  method: get\n  operationId: listPartners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/links\n  method: post\n  operationId: createPartnerLink\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/links\n  method: get\n  operationId: retrievePartnerLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/links/upsert\n  method: put\n  operationId: upsertPartnerLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/analytics\n  method: get\n  operationId: retrievePartnerAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /partners/ban\n  method: post\n  operationId: banPartner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/deactivate\n  method: post\n  operationId: deactivatePartner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payouts\n  method: get\n  operationId: listPayouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program-applications\n  method: get\n  operationId: listProgramApplications\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /program-applications/approve\n  method: post\n  operationId: approveProgramApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /program-applications/reject\n  method: post\n  operationId: rejectProgramApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /qr\n  method: get\n  operationId: getQRCode\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: post\n  operationId: createTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags\n  method: get\n  operationId: getTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{id}\n  method: patch\n  operationId: updateTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{id}\n  method: delete\n\
  \  operationId: deleteTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /track/lead\n  method: post\n  operationId: trackLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /track/sale\n  method: post\n  operationId: trackSale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /track/open\n\
  \  method: post\n  operationId: trackOpen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/dub/agentic-access/dub-agentic-access.yml
summary_line: 57 operations · 37 acting
tags:
- Link Management
- URL Shorteners
- Analytics
- Conversion Tracking
- Affiliate Programs
- Open Source
---
