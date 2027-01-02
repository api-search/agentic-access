---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 30
api_specs:
- filename: red-sift-audit-logs-api-openapi.yml
  format: yaml
  label: Red Sift Audit Logs API
  slug: red-sift-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-audit-logs-api-openapi.yml
- filename: red-sift-bulk-api-openapi.yml
  format: yaml
  label: Red Sift Bulk API
  slug: red-sift-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-bulk-api-openapi.yml
- filename: red-sift-dmarc-aggregate-reporting-api-openapi.yml
  format: yaml
  label: Red Sift DMARC Aggregate Reporting API
  slug: red-sift-dmarc-aggregate-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dmarc-aggregate-reporting-api-openapi.yml
- filename: red-sift-dmarc-analyst-api-openapi.yml
  format: yaml
  label: Red Sift DMARC Analyst API
  slug: red-sift-dmarc-analyst-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dmarc-analyst-api-openapi.yml
- filename: red-sift-dmarc-guardian-api-openapi.yml
  format: yaml
  label: Red Sift DMARC Guardian API
  slug: red-sift-dmarc-guardian-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dmarc-guardian-api-openapi.yml
- filename: red-sift-dns-history-api-openapi.yml
  format: yaml
  label: Red Sift DNS History API
  slug: red-sift-dns-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dns-history-api-openapi.yml
- filename: red-sift-domains-api-openapi.yml
  format: yaml
  label: Red Sift Domains API
  slug: red-sift-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-domains-api-openapi.yml
- filename: red-sift-dynamic-dkim-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic DKIM API
  slug: red-sift-dynamic-dkim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-dkim-api-openapi.yml
- filename: red-sift-dynamic-dmarc-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic DMARC API
  slug: red-sift-dynamic-dmarc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-dmarc-api-openapi.yml
- filename: red-sift-dynamic-mta-sts-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic MTA-STS API
  slug: red-sift-dynamic-mta-sts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-mta-sts-api-openapi.yml
- filename: red-sift-dynamic-services-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic Services API
  slug: red-sift-dynamic-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-services-api-openapi.yml
- filename: red-sift-dynamic-spf-api-openapi.yml
  format: yaml
  label: Red Sift Dynamic SPF API
  slug: red-sift-dynamic-spf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-dynamic-spf-api-openapi.yml
- filename: red-sift-email-sources-api-openapi.yml
  format: yaml
  label: Red Sift Email Sources API
  slug: red-sift-email-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-email-sources-api-openapi.yml
- filename: red-sift-investigate-api-openapi.yml
  format: yaml
  label: Red Sift Investigate API
  slug: red-sift-investigate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-investigate-api-openapi.yml
- filename: red-sift-tags-api-openapi.yml
  format: yaml
  label: Red Sift Tags API
  slug: red-sift-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-tags-api-openapi.yml
- filename: red-sift-tls-reports-api-openapi.yml
  format: yaml
  label: Red Sift TLS Reports API
  slug: red-sift-tls-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-tls-reports-api-openapi.yml
- filename: red-sift-tools-api-openapi.yml
  format: yaml
  label: Red Sift Tools API
  slug: red-sift-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-sift/openapi/red-sift-tools-api-openapi.yml
consequence_counts:
  physical: 1
  read: 30
  safety-critical: 1
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Red Sift Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /dynamic-services/{domain}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /dynamic-mta-sts/{domain}/setup
operation_count: 59
overview: 'Red Sift exposes 59 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 27 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Red Sift
provider_slug: red-sift
slug: red-sift-agentic-access
source_filename: red-sift-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/ondmarc-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    connected: 30\n    acting: 29\n  by_consequence:\n    read: 30\n    write: 27\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /reports/aggregate/sources\n  method: get\n  operationId: v2_aggregate_reports_sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/aggregate/hostnames\n  method: get\n  operationId: v2_aggregate_reports_hostnames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/aggregate/ips\n  method: get\n  operationId: v2_aggregate_reports_ips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/aggregate/statuses\n  method: get\n  operationId: v2_aggregate_reports_statuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/aggregate/receivers\n  method: get\n  operationId: v2_aggregate_reports_receivers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/aggregate/locations\n  method: get\n  operationId: v2_aggregate_reports_locations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /reports/aggregate/delivery\n  method: get\n  operationId: v2_aggregate_reports_delivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/aggregate/results\n  method: get\n  operationId: v2_aggregate_reports_results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/tls/summary\n  method: get\n  operationId: tls_reports_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/tls/overview\n  method: get\n  operationId: tls_reports_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/aggregate/analyst\n  method:\
  \ get\n  operationId: v2_aggregate_reports_analyst\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit-logs\n  method: get\n  operationId: v2_audit_logs_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /investigate/emails\n  method: get\n  operationId: v2_investigate_emails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /investigate/emails/{jmap_id}\n  method: get\n  operationId: v2_investigate_email\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns-history\n  method: get\n  operationId: v2_dns_history_list\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: post\n  operationId: v2_tag_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags\n  method: get\n  operationId: v2_tags_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{tag_id}\n  method: put\n  operationId: v2_tag_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{tag_id}\n\
  \  method: delete\n  operationId: v2_tag_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{tag_id}/domain/{domain}\n  method: put\n  operationId: v2_domain_tag_add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{tag_id}/domain/{domain}\n  method: delete\n  operationId: v2_domain_tag_remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /tags/domain/{domain}\n  method: get\n  operationId: v2_domain_tags_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/domain/{domain}\n  method: post\n  operationId: v2_domain_tag_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bulk/domains\n  method: post\n  operationId: v2_bulk_add_domains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /bulk/{bulk_event_type}/status\n  method: get\n  operationId: v2_bulk_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dmarc-guardian\n  method: get\n  operationId: v2_dmarc_guardian_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dmarc-guardian/{issue_id}\n  method: patch\n  operationId: v2_dmarc_guardian_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains-reporting\n  method: get\n  operationId: v2_reporting_domains_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/flat\n  method: get\n  operationId: v2_domains_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains\n  method: get\n  operationId: v2_domains_fetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains\n  method: post\n  operationId: v2_domain_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{domain}\n  method: delete\n  operationId: v2_domain_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{domain}\n  method: patch\n  operationId: v2_domain_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-sources\n  method: get\n  operationId: v2_domain_email_sources_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email-sources\n  method: put\n  operationId: v2_domain_email_sources_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-sources\n  method: delete\n  operationId: v2_domain_email_sources_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-services/{domain}\n  method: get\n  operationId: v2_dynamic_services_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dynamic-services/{domain}\n  method: put\n  operationId: v2_dynamic_services_enable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-services/{domain}\n  method: delete\n  operationId: v2_dynamic_services_disable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dynamic-spf/{domain}\n  method: get\n  operationId: v2_dynamic_spf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dynamic-spf/{domain}\n  method: put\n  operationId: v2_dynamic_spf_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-spf/{domain}\n  method: patch\n  operationId: v2_dynamic_spf_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-spf/{domain}\n  method: delete\n  operationId: v2_dynamic_spf_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-mta-sts/{domain}/setup\n  method: post\n  operationId: v2_dynamic_mta_sts_provision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-mta-sts/{domain}/certificate-reissue\n  method: post\n  operationId: v2_dynamic_mta_sts_reissue_certificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-mta-sts/{domain}\n  method: get\n  operationId: v2_dynamic_mta_sts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dynamic-mta-sts/{domain}\n  method: put\n  operationId: v2_dynamic_mta_sts_put\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-mta-sts/{domain}\n  method: patch\n  operationId: v2_dynamic_mta_sts_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-mta-sts/{domain}\n  method: delete\n  operationId: v2_dynamic_mta_sts_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-dmarc/{domain}\n\
  \  method: get\n  operationId: v2_dynamic_dmarc_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dynamic-dmarc/{domain}\n  method: put\n  operationId: v2_dynamic_dmarc_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-dmarc/{domain}\n  method: patch\n  operationId: v2_dynamic_dmarc_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-dmarc/{domain}\n  method: delete\n  operationId: v2_dynamic_dmarc_delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-dkim/{domain}\n  method: get\n  operationId: v2_dynamic_dkim_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dynamic-dkim/{domain}\n  method: put\n  operationId: v2_dynamic_dkim_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-dkim/{domain}\n  method: patch\n  operationId: v2_dynamic_dkim_patch\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dynamic-dkim/{domain}\n  method: delete\n  operationId: v2_dynamic_dkim_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/{domain}/bimi-readiness\n  method: get\n  operationId: v2_domain_bimi_readiness_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/domain-analyzer/{domain}\n  method: get\n  operationId: v2_domain_analyzer\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/red-sift/agentic-access/red-sift-agentic-access.yml
summary_line: 59 operations · 29 acting · 1 human-in-the-loop
tags:
- Security
- Cybersecurity
- Threat Detection
- Incident Response
- Automation
---
