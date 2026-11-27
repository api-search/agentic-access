---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 28
api_specs:
- filename: email-spam-tester-com-free-dns-tools-api-openapi.yml
  format: yaml
  label: Free Email Spam Tester Free DNS tools API
  slug: email-spam-tester-com-free-dns-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-spam-tester-com/openapi/email-spam-tester-com-free-dns-tools-api-openapi.yml
- filename: email-spam-tester-com-health-api-openapi.yml
  format: yaml
  label: Free Email Spam Tester Health API
  slug: email-spam-tester-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-spam-tester-com/openapi/email-spam-tester-com-health-api-openapi.yml
- filename: email-spam-tester-com-inbox-api-openapi.yml
  format: yaml
  label: Free Email Spam Tester Inbox API
  slug: email-spam-tester-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-spam-tester-com/openapi/email-spam-tester-com-inbox-api-openapi.yml
- filename: email-spam-tester-com-inbox-placement-api-openapi.yml
  format: yaml
  label: Free Email Spam Tester Inbox placement API
  slug: email-spam-tester-com-inbox-placement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-spam-tester-com/openapi/email-spam-tester-com-inbox-placement-api-openapi.yml
- filename: email-spam-tester-com-infra-checks-api-openapi.yml
  format: yaml
  label: Free Email Spam Tester Infra checks API
  slug: email-spam-tester-com-infra-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-spam-tester-com/openapi/email-spam-tester-com-infra-checks-api-openapi.yml
- filename: email-spam-tester-com-keys-api-openapi.yml
  format: yaml
  label: Free Email Spam Tester Keys API
  slug: email-spam-tester-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-spam-tester-com/openapi/email-spam-tester-com-keys-api-openapi.yml
- filename: email-spam-tester-com-tests-api-openapi.yml
  format: yaml
  label: Free Email Spam Tester Tests API
  slug: email-spam-tester-com-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-spam-tester-com/openapi/email-spam-tester-com-tests-api-openapi.yml
consequence_counts:
  read: 28
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Free Email Spam Tester Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'Free Email Spam Tester exposes 33 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Free Email Spam Tester
provider_slug: email-spam-tester-com
slug: email-spam-tester-com-agentic-access
source_filename: email-spam-tester-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-06'\nmethod: generated\nsource: openapi/email-spam-tester-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 28\n    acting: 5\n  by_consequence:\n    read: 28\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: health_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health/deep\n  method: get\n  operationId: deep_api_health_deep_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/placement/availability\n\
  \  method: get\n  operationId: availability_api_v1_placement_availability_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/placement\n  method: post\n  operationId: create_api_v1_placement_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/placement/by-score/{score_slug}\n  method: get\n  operationId: report_for_score_api_v1_placement_by_score__score_slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/placement/{slug}\n  method: get\n  operationId: report_api_v1_placement__slug__get\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: post\n  operationId: create_key_api_v1_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/me\n  method: get\n  operationId: me_api_v1_keys_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/spf\n  method: get\n  operationId: spf_tool_api_v1_tools_spf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/dmarc\n  method: get\n  operationId:\
  \ dmarc_tool_api_v1_tools_dmarc_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/dkim\n  method: get\n  operationId: dkim_tool_api_v1_tools_dkim_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/blocklist\n  method: get\n  operationId: blocklist_tool_api_v1_tools_blocklist_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/mx\n  method: get\n  operationId: mx_tool_api_v1_tools_mx_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/bimi\n  method: get\n  operationId: bimi_tool_api_v1_tools_bimi_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/ptr\n  method: get\n  operationId: ptr_tool_api_v1_tools_ptr_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/mta-sts\n  method: get\n  operationId: mta_sts_tool_api_v1_tools_mta_sts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/tls-rpt\n  method: get\n  operationId: tls_rpt_tool_api_v1_tools_tls_rpt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/dnssec\n  method: get\n  operationId: dnssec_tool_api_v1_tools_dnssec_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/smtp\n  method: get\n  operationId: smtp_tool_api_v1_tools_smtp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/dane\n  method: get\n  operationId: dane_tool_api_v1_tools_dane_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/ns\n  method: get\n  operationId: ns_tool_api_v1_tools_ns_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/registration\n  method: get\n  operationId: registration_tool_api_v1_tools_registration_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/header\n  method: post\n  operationId: header_tool_api_v1_tools_header_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/infra/check\n  method: get\n  operationId: check_api_v1_infra_check_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/infra/runs/{public_id}\n  method: get\n  operationId: read_run_api_v1_infra_runs__public_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/infra/domains/{domain}/runs\n  method: get\n  operationId:\
  \ list_runs_api_v1_infra_domains__domain__runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/infra/diff\n  method: get\n  operationId: diff_runs_api_v1_infra_diff_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/infra/checks\n  method: get\n  operationId: catalogue_api_v1_infra_checks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/inbox\n  method: post\n  operationId: create_inbox_api_v1_inbox_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /api/v1/tests/{slug}/locale\n  method: put\n  operationId: set_locale_api_v1_tests__slug__locale_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tests/{slug}/status\n  method: get\n  operationId: test_status_api_v1_tests__slug__status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tests/{slug}/message\n  method: get\n  operationId: message_api_v1_tests__slug__message_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tests/{slug}\n  method: get\n  operationId:\
  \ report_api_v1_tests__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/email-spam-tester-com/agentic-access/email-spam-tester-com-agentic-access.yml
summary_line: 33 operations · 5 acting
tags:
- Email
- Deliverability
- Spam
- Testing
- Free
---
