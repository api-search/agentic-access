---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 21
api_specs:
- filename: intodns-ai-ai-api-openapi.yml
  format: yaml
  label: IntoDNS.ai AI API
  slug: intodns-ai-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intodns-ai/openapi/intodns-ai-ai-api-openapi.yml
- filename: intodns-ai-dns-api-openapi.yml
  format: yaml
  label: IntoDNS.ai Dns API
  slug: intodns-ai-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intodns-ai/openapi/intodns-ai-dns-api-openapi.yml
- filename: intodns-ai-email-api-openapi.yml
  format: yaml
  label: IntoDNS.ai Email API
  slug: intodns-ai-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intodns-ai/openapi/intodns-ai-email-api-openapi.yml
- filename: intodns-ai-scan-api-openapi.yml
  format: yaml
  label: IntoDNS.ai Scan API
  slug: intodns-ai-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intodns-ai/openapi/intodns-ai-scan-api-openapi.yml
- filename: intodns-ai-system-api-openapi.yml
  format: yaml
  label: IntoDNS.ai System API
  slug: intodns-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intodns-ai/openapi/intodns-ai-system-api-openapi.yml
- filename: intodns-ai-web-api-openapi.yml
  format: yaml
  label: IntoDNS.ai Web API
  slug: intodns-ai-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intodns-ai/openapi/intodns-ai-web-api-openapi.yml
consequence_counts:
  read: 21
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: IntoDNS.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'IntoDNS.ai exposes 30 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IntoDNS.ai
provider_slug: intodns-ai
slug: intodns-ai-agentic-access
source_filename: intodns-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/intodns-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 21\n    acting: 9\n  by_consequence:\n    read: 21\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /scan/quick\n  method: get\n  operationId: quickScan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scan/nis2\n  method: get\n  operationId: nis2Quickscan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scan/deep\n  method: post\n  operationId:\
  \ deepScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/lookup\n  method: get\n  operationId: dnsLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/dnssec\n  method: get\n  operationId: dnssecValidation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/propagation\n  method: get\n  operationId: dnsPropagation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/check\n  method: get\n  operationId: emailCheck\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/spf\n  method: get\n  operationId: spfCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/spf/generate\n  method: post\n  operationId: generateSpfRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email/dkim\n  method: get\n  operationId: dkimDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/dmarc\n  method: get\n  operationId: dmarcCheck\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/dmarc/generate\n  method: post\n  operationId: generateDmarcRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email/bimi\n  method: get\n  operationId: bimiCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/mta-sts\n  method: get\n  operationId: mtaStsCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/smtp-tls\n  method: get\n  operationId: smtpTlsCheck\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/fcrdns\n  method: get\n  operationId: fcrdnsCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/blacklist\n  method: get\n  operationId: blacklistCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/sender-requirements\n  method: get\n  operationId: senderRequirementsCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/tlsa\n  method: get\n  operationId: tlsaCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/tlsa/generate\n \
  \ method: post\n  operationId: generateTlsaRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /security-headers/analyze\n  method: get\n  operationId: analyzeSecurityHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /security-headers/generate\n  method: post\n  operationId: generateSecurityHeaders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /csp/scan\n  method: post\n  operationId: scanCsp\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /report/everything\n  method: get\n  operationId: everythingReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report/snapshot\n  method: get\n  operationId: createReportSnapshotLegacyGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /report/snapshot\n  method: post\n  operationId: createReportSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /report/snapshot/{snapshotId}\n  method: get\n  operationId: readReportSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/explain\n  method: post\n  operationId: aiExplain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai/fix\n  method: post\n  operationId: aiFix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n\
  \  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/intodns-ai/agentic-access/intodns-ai-agentic-access.yml
summary_line: 30 operations · 9 acting
tags:
- DNS
- Email Security
- Artificial Intelligence
---
