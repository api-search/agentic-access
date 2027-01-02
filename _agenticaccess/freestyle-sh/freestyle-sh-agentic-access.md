---
acting_count: 142
action_class_counts:
  acting: 142
  connected: 126
api_specs:
- filename: freestyle-sh-auth-api-openapi.yml
  format: yaml
  label: Freestyle Auth API
  slug: freestyle-sh-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-auth-api-openapi.yml
- filename: freestyle-sh-certs-api-openapi.yml
  format: yaml
  label: Freestyle Certs API
  slug: freestyle-sh-certs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-certs-api-openapi.yml
- filename: freestyle-sh-cron-api-openapi.yml
  format: yaml
  label: Freestyle Cron API
  slug: freestyle-sh-cron-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-cron-api-openapi.yml
- filename: freestyle-sh-dns-api-openapi.yml
  format: yaml
  label: Freestyle DNS API
  slug: freestyle-sh-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-dns-api-openapi.yml
- filename: freestyle-sh-execute-api-openapi.yml
  format: yaml
  label: Freestyle Execute API
  slug: freestyle-sh-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-execute-api-openapi.yml
- filename: freestyle-sh-git-api-openapi.yml
  format: yaml
  label: Freestyle Git API
  slug: freestyle-sh-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-git-api-openapi.yml
- filename: freestyle-sh-identity-api-openapi.yml
  format: yaml
  label: Freestyle Identity API
  slug: freestyle-sh-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-identity-api-openapi.yml
- filename: freestyle-sh-observability-api-openapi.yml
  format: yaml
  label: Freestyle Observability API
  slug: freestyle-sh-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-observability-api-openapi.yml
- filename: freestyle-sh-web-api-openapi.yml
  format: yaml
  label: Freestyle Web API
  slug: freestyle-sh-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-web-api-openapi.yml
- filename: freestyle-sh-background-requests-api-openapi.yml
  format: yaml
  label: Freestyle Background requests API
  slug: freestyle-sh-background-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-background-requests-api-openapi.yml
- filename: freestyle-sh-filesystem-api-openapi.yml
  format: yaml
  label: Freestyle Filesystem API
  slug: freestyle-sh-filesystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-filesystem-api-openapi.yml
- filename: freestyle-sh-firewall-api-openapi.yml
  format: yaml
  label: Freestyle Firewall API
  slug: freestyle-sh-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-firewall-api-openapi.yml
- filename: freestyle-sh-hardware-api-openapi.yml
  format: yaml
  label: Freestyle Hardware API
  slug: freestyle-sh-hardware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-hardware-api-openapi.yml
- filename: freestyle-sh-identities-api-openapi.yml
  format: yaml
  label: Freestyle Identities API
  slug: freestyle-sh-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-identities-api-openapi.yml
- filename: freestyle-sh-snapshots-api-openapi.yml
  format: yaml
  label: Freestyle Snapshots API
  slug: freestyle-sh-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-snapshots-api-openapi.yml
- filename: freestyle-sh-tls-api-openapi.yml
  format: yaml
  label: Freestyle TLS API
  slug: freestyle-sh-tls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-tls-api-openapi.yml
- filename: freestyle-sh-tunnels-api-openapi.yml
  format: yaml
  label: Freestyle Tunnels API
  slug: freestyle-sh-tunnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-tunnels-api-openapi.yml
- filename: freestyle-sh-vms-api-openapi.yml
  format: yaml
  label: Freestyle VMs API
  slug: freestyle-sh-vms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-vms-api-openapi.yml
- filename: freestyle-sh-vpcs-api-openapi.yml
  format: yaml
  label: Freestyle VPCs API
  slug: freestyle-sh-vpcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-vpcs-api-openapi.yml
- filename: freestyle-sh-customers-api-openapi.yml
  format: yaml
  label: Freestyle Customers API
  slug: freestyle-sh-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-customers-api-openapi.yml
- filename: freestyle-sh-domains-api-openapi.yml
  format: yaml
  label: Freestyle Domains API
  slug: freestyle-sh-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-domains-api-openapi.yml
consequence_counts:
  physical: 6
  read: 126
  safety-critical: 7
  write: 129
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 7
kind: agentic-access
layout: agentic-access
method: generated
name: Freestyle Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /identities/{identity_id}/permissions/vm/{vm_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /identities/{identity_id}/tokens/{token_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /identity/v1/identities/{identity}/permissions/git/{repo}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /identity/v1/identities/{identity}/permissions/vm/{vm_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /identity/v1/identities/{identity}/tokens/{token}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v5/identities/{identity_id}/permissions/vm/{vm_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v5/identities/{identity_id}/tokens/{token_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /domains/v1/certs/{domain}/wildcard
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /domains/v1/certs/{domain}/wildcard
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /web/v1/deployment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /web/v1/deployments/{deployment_id}/fetch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /web/v1/deployments/{deployment_id}/fetch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /web/v1/deployments/{deployment_id}/fetch
operation_count: 268
overview: 'Freestyle exposes 268 API operations that an AI agent could call, of which 142 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 126 read, 129 write, 6 physical, and 7 safety-critical.


  7 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Freestyle
provider_slug: freestyle-sh
slug: freestyle-sh-agentic-access
source_filename: freestyle-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/freestyle-sh-auth-api-openapi.yml, openapi/freestyle-sh-background-requests-api-openapi.yml,\n  openapi/freestyle-sh-certs-api-openapi.yml, openapi/freestyle-sh-cron-api-openapi.yml, openapi/freestyle-sh-dns-api-openapi.yml,\n  openapi/freestyle-sh-domains-api-openapi.yml, openapi/freestyle-sh-execute-api-openapi.yml,\n  openapi/freestyle-sh-filesystem-api-openapi.yml, openapi/freestyle-sh-firewall-api-openapi.yml,\n  openapi/freestyle-sh-git-api-openapi.yml, openapi/freestyle-sh-hardware-api-openapi.yml, openapi/freestyle-sh-identities-api-openapi.yml,\n  openapi/freestyle-sh-identity-api-openapi.yml, openapi/freestyle-sh-observability-api-openapi.yml,\n  openapi/freestyle-sh-snapshots-api-openapi.yml, openapi/freestyle-sh-tls-api-openapi.yml,\n  openapi/freestyle-sh-tunnels-api-openapi.yml, openapi/freestyle-sh-vms-api-openapi.yml, openapi/freestyle-sh-vpcs-api-openapi.yml,\n  openapi/freestyle-sh-web-api-openapi.yml\n\
  description: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 268\n  by_action_class:\n    connected: 126\n    acting: 142\n  by_consequence:\n    read: 126\n    physical: 6\n    write: 129\n    safety-critical: 7\n  human_in_the_loop_required: 7\noperations:\n- path: /auth/v1/background-requests/{request_id}\n  method: get\n  operationId: handle_get_background_request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/v1/whoami\n  method: get\n  operationId: handle_whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /background-requests/{requestId}\n\
  \  method: get\n  operationId: get_background_request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/background-requests/{requestId}\n  method: get\n  operationId: getV5BackgroundRequestsByRequestId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/v1/certs/{domain}/wildcard\n  method: post\n  operationId: handle_verify_wildcard\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cron/schedules\n  method: get\n  operationId: handle_list_schedules\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cron/schedules\n  method: post\n  operationId: handle_create_schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cron/schedules/{id}\n  method: get\n  operationId: handle_get_schedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cron/schedules/{id}\n  method: delete\n  operationId: handle_delete_schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cron/schedules/{id}\n  method: patch\n  operationId: handle_update_schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cron/schedules/{id}/executions\n  method: get\n  operationId: handle_list_schedule_executions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cron/schedules/{id}/metrics-timeline\n  method: get\n  operationId: handle_get_metrics_timeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cron/schedules/{id}/success-rate\n  method: get\n  operationId:\
  \ handle_get_schedule_success_rate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/v1/records\n  method: get\n  operationId: handle_list_records\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/v1/records\n  method: post\n  operationId: handle_create_record\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/v1/records\n  method: delete\n  operationId: handle_delete_record\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/v1/certs/{domain}/wildcard\n  method: post\n  operationId: handle_verify_wildcard\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/v1/domains\n  method: get\n  operationId: handle_list_domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/v1/mappings\n  method: get\n  operationId: handle_list_domain_mappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /domains/v1/mappings/{domain}\n  method: post\n  operationId: handle_insert_domain_mapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/v1/mappings/{domain}\n  method: delete\n  operationId: handle_delete_domain_mapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/v1/verifications\n  method: get\n  operationId: handle_list_domain_verification_requests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /domains/v1/verifications\n  method: put\n  operationId: handle_verify_domain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/v1/verifications\n  method: post\n  operationId: handle_create_domain_verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/v1/verifications\n  method: delete\n  operationId: handle_delete_domain_verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /certificates\n  method: get\n  operationId: list_certificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /certificates/wildcard\n  method: post\n  operationId: request_wildcard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains\n  method: get\n  operationId: list_domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/placeholder\n  method: get\n  operationId: get_placeholder_branding\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains/placeholder\n  method: put\n  operationId: set_placeholder_branding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domains/placeholder\n  method: delete\n  operationId: delete_placeholder_branding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/certificates\n  method: get\n  operationId: getV5Certificates\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/certificates/wildcard\n  method: post\n  operationId: postV5CertificatesWildcard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/domains\n  method: get\n  operationId: getV5Domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/domains/placeholder\n  method: get\n  operationId: getV5DomainsPlaceholder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/domains/placeholder\n  method: put\n  operationId: putV5DomainsPlaceholder\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/domains/placeholder\n  method: delete\n  operationId: deleteV5DomainsPlaceholder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/verifications\n  method: get\n  operationId: list_verifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/verifications\n  method: post\n  operationId: create_verification\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/verifications/{domainOrId}\n  method: get\n  operationId: get_verification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/verifications/{domainOrId}\n  method: put\n  operationId: verify_domain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/verifications/{domainOrId}\n  method: delete\n  operationId: delete_verification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verifications\n  method: get\n  operationId: getVerifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verifications\n  method: post\n  operationId: postVerifications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verifications/{domainOrId}\n  method: get\n  operationId: getVerificationsByDomainOrId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /verifications/{domainOrId}\n  method: put\n  operationId: putVerificationsByDomainOrId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verifications/{domainOrId}\n  method: delete\n  operationId: deleteVerificationsByDomainOrId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /execute/v1/deployments\n  method: get\n  operationId: handle_list_execute_runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /execute/v1/deployments/{deployment}\n  method: get\n  operationId: handle_get_execute_run\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /execute/v1/deployments/{deployment}/output\n  method: get\n  operationId: handle_get_execute_run_output\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /execute/v3/script\n  method: post\n  operationId: handle_execute_script_v3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/vms/{vmIdOrSlug}/fs/dir\n  method: get\n  operationId: read_dir\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/vms/{vmIdOrSlug}/fs/exists\n  method: get\n  operationId: path_exists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/vms/{vmIdOrSlug}/fs/mkdir\n  method: post\n  operationId: make_dir\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/vms/{vmIdOrSlug}/fs/read\n  method: get\n  operationId: read_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/vms/{vmIdOrSlug}/fs/remove\n  method: delete\n  operationId: remove_path\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/vms/{vmIdOrSlug}/fs/stat\n  method: get\n  operationId: stat_path\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/vms/{vmIdOrSlug}/fs/uploads\n  method: post\n  operationId: begin_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/vms/{vmIdOrSlug}/fs/uploads/{uploadId}\n  method: get\n  operationId: upload_status\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/vms/{vmIdOrSlug}/fs/uploads/{uploadId}\n  method: put\n  operationId: upload_chunk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/vms/{vmIdOrSlug}/fs/uploads/{uploadId}\n  method: delete\n  operationId: abort_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/vms/{vmIdOrSlug}/fs/uploads/{uploadId}/commit\n  method: post\n  operationId: commit_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/vms/{vmIdOrSlug}/fs/write\n  method: put\n  operationId: write_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vms/{vmIdOrSlug}/fs/dir\n  method: get\n  operationId: getVmsByVmIdOrSlugFsDir\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vms/{vmIdOrSlug}/fs/exists\n  method: get\n  operationId: getVmsByVmIdOrSlugFsExists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /vms/{vmIdOrSlug}/fs/mkdir\n  method: post\n  operationId: postVmsByVmIdOrSlugFsMkdir\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vms/{vmIdOrSlug}/fs/read\n  method: get\n  operationId: getVmsByVmIdOrSlugFsRead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vms/{vmIdOrSlug}/fs/remove\n  method: delete\n  operationId: deleteVmsByVmIdOrSlugFsRemove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /vms/{vmIdOrSlug}/fs/stat\n  method: get\n  operationId: getVmsByVmIdOrSlugFsStat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vms/{vmIdOrSlug}/fs/uploads\n  method: post\n  operationId: postVmsByVmIdOrSlugFsUploads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vms/{vmIdOrSlug}/fs/uploads/{uploadId}\n  method: get\n  operationId: getVmsByVmIdOrSlugFsUploadsByUploadId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vms/{vmIdOrSlug}/fs/uploads/{uploadId}\n  method: put\n  operationId: putVmsByVmIdOrSlugFsUploadsByUploadId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vms/{vmIdOrSlug}/fs/uploads/{uploadId}\n  method: delete\n  operationId: deleteVmsByVmIdOrSlugFsUploadsByUploadId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vms/{vmIdOrSlug}/fs/uploads/{uploadId}/commit\n  method: post\n  operationId: postVmsByVmIdOrSlugFsUploadsByUploadIdCommit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vms/{vmIdOrSlug}/fs/write\n  method: put\n  operationId: putVmsByVmIdOrSlugFsWrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /firewall/evaluate\n  method: post\n  operationId: evaluate_firewall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /firewall/rules\n  method: get\n  operationId: list_firewall_rules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /firewall/rules\n  method: post\n  operationId: create_firewall_rule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /firewall/rules/{ruleId}\n  method: get\n  operationId: get_firewall_rule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /firewall/rules/{ruleId}\n  method: delete\n  operationId: delete_firewall_rule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/firewall/evaluate\n\
  \  method: post\n  operationId: postV5FirewallEvaluate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/firewall/rules\n  method: get\n  operationId: getV5FirewallRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/firewall/rules\n  method: post\n  operationId: postV5FirewallRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/firewall/rules/{ruleId}\n  method: get\n  operationId: getV5FirewallRulesByRuleId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/firewall/rules/{ruleId}\n  method: delete\n  operationId: deleteV5FirewallRulesByRuleId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /git/v1/repo\n  method: get\n  operationId: handle_list_repositories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /git/v1/repo\n  method: post\n  operationId: handle_create_repo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /git/v1/repo/{repo_id}/default-branch\n  method: get\n  operationId: handle_get_default_branch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /git/v1/repo/{repo_id}/default-branch\n  method: put\n  operationId: handle_set_default_branch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /git/v1/repo/{repo_id}/github-sync\n  method: get\n  operationId: get_github_sync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /git/v1/repo/{repo_id}/github-sync\n\
  \  method: post\n  operationId: configure_github_sync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /git/v1/repo/{repo_id}/github-sync\n  method: delete\n  operationId: remove_github_sync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /git/v1/repo/{repo_id}/visibility\n  method: get\n  operationId: handle_get_visibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /git/v1/repo/{repo_id}/visibility\n  method:\
  \ put\n  operationId: handle_set_visibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /git/v1/repo/{repo}\n  method: get\n  operationId: handle_get_repo_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /git/v1/repo/{repo}\n  method: delete\n  operationId: handle_delete_repo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /git/v1/repo/{repo}/commits\n  method: post\n  operationId: handle_create_commit\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /git/v1/repo/{repo}/compare\n  method: get\n  operationId: handle_compare_commits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /git/v1/repo/{repo}/contents/{path}\n  method: get\n  operationId: handle_get_contents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /git/v1/repo/{repo}/git/blobs/{hash}\n  method: get\n  operationId: handle_get_blob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /git/v1/repo/{repo}/git/commits\n  method: get\n  operationId: handle_list_commits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /git/v1/repo/{repo}/git/commits\n  method: post\n  operationId: handle_create_odb_commit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /git/v1/repo/{repo}/git/commits/{hash}\n  method: get\n  operationId: handle_get_commit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /git/v1/repo/{repo}/git/refs/heads/\n  method: get\n  operationId: handle_list_branches\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /git/v1/repo/{repo}/git/refs/heads/{*branch}\n  method: post\n  operationId: handle_create_branch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /git/v1/repo/{repo}/git/refs/heads/{branch}\n  method: get\n  operationId: handle_get_ref_branch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /git/v1/repo/{repo}/git/refs/tags/\n  method: get\n  operationId: handle_list_tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (79\
  \ KB total) ---\n# Full source: https://artifacts.apis.io/freestyle-sh/agentic-access/freestyle-sh-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/freestyle-sh/agentic-access/freestyle-sh-agentic-access.yml
summary_line: 268 operations · 142 acting · 7 human-in-the-loop
tags:
- Artificial Intelligence
- Agents
- Sandbox
- VMs
- MicroVM
- Version Control
- Code Execution
- JavaScript
- TypeScript
- Serverless
- Hosting
- Developer Tools
- Infrastructure
---
