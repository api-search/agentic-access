---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 9
api_specs:
- filename: firstsales-io-analyze-api-openapi.yml
  format: yaml
  label: FirstSales Analyze API
  slug: firstsales-io-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firstsales-io/openapi/firstsales-io-analyze-api-openapi.yml
- filename: firstsales-io-dns-api-openapi.yml
  format: yaml
  label: FirstSales DNS API
  slug: firstsales-io-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firstsales-io/openapi/firstsales-io-dns-api-openapi.yml
- filename: firstsales-io-domain-api-openapi.yml
  format: yaml
  label: FirstSales Domain API
  slug: firstsales-io-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firstsales-io/openapi/firstsales-io-domain-api-openapi.yml
- filename: firstsales-io-email-api-openapi.yml
  format: yaml
  label: FirstSales Email API
  slug: firstsales-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firstsales-io/openapi/firstsales-io-email-api-openapi.yml
- filename: firstsales-io-mail-tester-api-openapi.yml
  format: yaml
  label: FirstSales Mail Tester API
  slug: firstsales-io-mail-tester-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firstsales-io/openapi/firstsales-io-mail-tester-api-openapi.yml
- filename: firstsales-io-system-api-openapi.yml
  format: yaml
  label: FirstSales System API
  slug: firstsales-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firstsales-io/openapi/firstsales-io-system-api-openapi.yml
- filename: firstsales-io-tutorials-api-openapi.yml
  format: yaml
  label: FirstSales Tutorials API
  slug: firstsales-io-tutorials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firstsales-io/openapi/firstsales-io-tutorials-api-openapi.yml
consequence_counts:
  read: 9
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FirstSales Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'FirstSales exposes 20 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FirstSales
provider_slug: firstsales-io
slug: firstsales-io-agentic-access
source_filename: firstsales-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/firstsales-io-analyze-api-openapi.yml, openapi/firstsales-io-dns-api-openapi.yml,\n  openapi/firstsales-io-domain-api-openapi.yml, openapi/firstsales-io-email-api-openapi.yml,\n  openapi/firstsales-io-mail-tester-api-openapi.yml, openapi/firstsales-io-system-api-openapi.yml,\n  openapi/firstsales-io-tutorials-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 11\n    connected: 9\n  by_consequence:\n    write: 11\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/analyze/spam\n  method: post\n  operationId: analyzeSpamScore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/analyze/subject-line\n  method: post\n  operationId: analyzeSubjectLine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/analyze/cold-email\n  method: post\n  operationId: analyzeColdEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/analyze/email-body\n  method: post\n  operationId: analyzeEmailBody\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/analyze/personalization\n  method: post\n  operationId: analyzePersonalization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/dns/check\n  method: post\n  operationId: checkDnsRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/dns/dkim\n\
  \  method: post\n  operationId: checkDkimRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/dns/validate\n  method: post\n  operationId: validateDnsAuthentication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dns/reverse\n  method: post\n  operationId: reverseDnsLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/domain/age\n  method: post\n  operationId: getDomainAge\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domain/dns-records\n  method: post\n  operationId: getDomainDnsRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domain/subdomains\n  method: post\n  operationId: findSubdomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/email/validate\n  method: post\n  operationId: validateEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/email/disposable\n  method: post\n  operationId: checkDisposableEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/email/catchall\n  method: post\n  operationId: checkCatchAllDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/mail-tester/generate\n  method: post\n  operationId: createMailTestInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/mail-tester/check\n  method: get\n  operationId: getMailTestReport\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/tutorials\n  method: get\n  operationId: listTutorials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/tutorials/{slug}\n  method: get\n  operationId: getTutorialBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/firstsales-io/agentic-access/firstsales-io-agentic-access.yml
summary_line: 20 operations · 11 acting
tags:
- AI outbound sales
- Cold Email
- Email Warm-up
- Lead Generation
---
