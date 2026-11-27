---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 39
api_specs:
- filename: namefi-io-admin-api-openapi.yml
  format: yaml
  label: Namefi Admin API
  slug: namefi-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-admin-api-openapi.yml
- filename: namefi-io-auth-api-openapi.yml
  format: yaml
  label: Namefi Auth API
  slug: namefi-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-auth-api-openapi.yml
- filename: namefi-io-balance-api-openapi.yml
  format: yaml
  label: Namefi Balance API
  slug: namefi-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-balance-api-openapi.yml
- filename: namefi-io-base-route-api-openapi.yml
  format: yaml
  label: Namefi Base Route API
  slug: namefi-io-base-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-base-route-api-openapi.yml
- filename: namefi-io-ddns-api-openapi.yml
  format: yaml
  label: Namefi Ddns API
  slug: namefi-io-ddns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-ddns-api-openapi.yml
- filename: namefi-io-dns-api-openapi.yml
  format: yaml
  label: Namefi Dns API
  slug: namefi-io-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-dns-api-openapi.yml
- filename: namefi-io-domain-config-api-openapi.yml
  format: yaml
  label: Namefi Domain Config API
  slug: namefi-io-domain-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-domain-config-api-openapi.yml
- filename: namefi-io-eip712-api-openapi.yml
  format: yaml
  label: Namefi Eip712 API
  slug: namefi-io-eip712-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-eip712-api-openapi.yml
- filename: namefi-io-oauth-api-openapi.yml
  format: yaml
  label: Namefi OAuth API
  slug: namefi-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-oauth-api-openapi.yml
- filename: namefi-io-orders-api-openapi.yml
  format: yaml
  label: Namefi Orders API
  slug: namefi-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-orders-api-openapi.yml
- filename: namefi-io-outbound-api-openapi.yml
  format: yaml
  label: Namefi Outbound API
  slug: namefi-io-outbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-outbound-api-openapi.yml
- filename: namefi-io-search-api-openapi.yml
  format: yaml
  label: Namefi Search API
  slug: namefi-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-search-api-openapi.yml
- filename: namefi-io-siwe-api-openapi.yml
  format: yaml
  label: Namefi Siwe API
  slug: namefi-io-siwe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-siwe-api-openapi.yml
- filename: namefi-io-studio-api-openapi.yml
  format: yaml
  label: Namefi Studio API
  slug: namefi-io-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-studio-api-openapi.yml
- filename: namefi-io-user-api-openapi.yml
  format: yaml
  label: Namefi User API
  slug: namefi-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namefi-io/openapi/namefi-io-user-api-openapi.yml
consequence_counts:
  physical: 3
  read: 39
  safety-critical: 1
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Namefi Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dns/ddns/keys/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/register-domain
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/register-domain-trial
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/register-domain/records
operation_count: 71
overview: 'Namefi exposes 71 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 39 read, 28 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Namefi
provider_slug: namefi-io
slug: namefi-io-agentic-access
source_filename: namefi-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/namefi-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    connected: 39\n    acting: 32\n  by_consequence:\n    read: 39\n    write: 28\n    safety-critical: 1\n    physical: 3\n  human_in_the_loop_required: 1\noperations:\n- path: /dns/records\n  method: get\n  operationId: getDnsRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/records\n  method: post\n  operationId: createDnsRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/record\n  method: put\n  operationId: updateDnsRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/record\n  method: delete\n  operationId: deleteDnsRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/records/batch\n  method: put\n  operationId: batchUpdateDnsRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/records/batch\n  method: post\n  operationId: batchCreateDnsRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/records/batch\n  method: delete\n  operationId: batchDeleteDnsRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/forwarding\n  method: put\n  operationId: toggleForwarding\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/auto-ens\n  method: put\n  operationId: toggleAutoEns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/vercel-anycast\n  method: put\n  operationId: toggleVercelAnyCastRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/park\n  method: post\n\
  \  operationId: parkDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/park\n  method: put\n  operationId: toggleDomainParking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/parked\n  method: get\n  operationId: isDomainParked\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/ddns/keys\n  method: get\n  operationId: listDdnsKeys\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/ddns/keys\n  method: post\n  operationId: createDdnsKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/ddns/keys/all\n  method: get\n  operationId: listAllDdnsKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/ddns/free-hostnames/options\n  method: get\n  operationId: listFreeDdnsHostnameOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/ddns/free-hostnames/check\n  method: get\n  operationId: checkFreeDdnsHostname\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/ddns/free-hostnames/suggest\n  method: get\n  operationId: suggestFreeDdnsHostnames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dns/ddns/free-hostnames/claim\n  method: post\n  operationId: claimFreeDdnsHostname\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dns/ddns/keys/revoke\n  method: post\n  operationId: revokeDdnsKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n   \
  \   purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dns/ddns/keys/archived\n  method: put\n  operationId: setDdnsKeyArchived\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domain-config/auto-renew\n  method: put\n  operationId: toggleAutoRenew\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domain-config/auto-renew\n  method: get\n  operationId: getAutoRenew\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/preferences\n  method: get\n  operationId: getUserPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/preferences\n  method: put\n  operationId: updateUserPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/domains\n  method: get\n  operationId: getUserDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/faucet\n  method: post\n  operationId: requestNfscFaucet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/orders\n  method: get\n  operationId: getUserOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{orderId}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/items\n  method: get\n  operationId: getOrderItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/register-domain-trial\n  method: post\n  operationId: registerDomainForTrial\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/register-domain\n  method: post\n  operationId: registerDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/register-domain/records\n  method: post\n  operationId: registerWithRecords\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{orderId}/payment-methods\n  method: get\n  operationId: getOrderPaymentMethodsDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/domain/{normalizedDomainName}\n  method: get\n  operationId: registerDomainX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mpp/domain/{normalizedDomainName}\n  method: get\n  operationId: registerDomainMPP\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /trial/domains/available\n  method: get\n  operationId: getDomainsAvailableForTrial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance/details\n  method: get\n  operationId: getBalanceDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/ai\n  method: post\n  operationId: streamAiDomainSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /search/availability\n  method: get\n  operationId: checkAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/bulk-availability\n  method: get\n  operationId: checkBulkAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/suggestions\n  method: get\n  operationId: getSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outbound/runs\n  method: get\n  operationId: listOutboundRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outbound/runs\n  method: post\n  operationId:\
  \ startOutboundRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outbound/runs/{runId}\n  method: get\n  operationId: getOutboundRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outbound/runs/{runId}/leads\n  method: get\n  operationId: listOutboundLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outbound/runs/{runId}/leads/{leadId}/outreach\n  method: post\n  operationId: prepareOutboundOutreach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /studio/generations\n  method: get\n  operationId: listStudioGenerations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /studio/generations/logo\n  method: post\n  operationId: generateStudioLogo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /studio/generations/poster\n  method: post\n  operationId: generateStudioPoster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /studio/generations/animation\n  method: post\n  operationId: generateStudioAnimation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /studio/generations/{generationId}\n  method: get\n  operationId: getStudioGeneration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /studio/generations/{generationId}\n  method: delete\n  operationId: deleteStudioGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /studio/domains\n  method: get\n  operationId: listStudioDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /studio/credits\n  method: get\n  operationId: getStudioCreditContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /siwe/nonce\n  method: get\n  operationId: getSiweNonce\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /siwe/message\n  method: get\n  operationId: prepareSiweMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /siwe/verify\n  method: post\n  operationId:\
  \ verifySiweSignature\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /siwe/allowed-chains\n  method: get\n  operationId: getAllowedChains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eip712/domain\n  method: get\n  operationId: getEip712Domain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eip712/types\n  method: get\n  operationId: getAllEip712Types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eip712/types-for-method\n  method:\
  \ get\n  operationId: getEip712TypesForMethod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/oauth/device/start\n  method: post\n  operationId: startDeviceAuth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/oauth/device/status\n  method: post\n  operationId: getDeviceAuthStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/oauth/token\n  method: post\n  operationId: exchangeOAuthCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/graphql/schema\n  method: get\n  operationId: getAdminGraphqlSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/graphql/schema/full\n  method: get\n  operationId: getAdminGraphqlFullSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/graphql\n  method: post\n  operationId: adminGraphqlQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/namefi-io/agentic-access/namefi-io-agentic-access.yml
summary_line: 71 operations · 32 acting · 1 human-in-the-loop
tags:
- Domain Registrar
- Tokenized Domains
- AI Agents
- On‑chain Domains
---
