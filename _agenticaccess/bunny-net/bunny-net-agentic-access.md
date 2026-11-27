---
acting_count: 87
action_class_counts:
  acting: 87
  connected: 39
api_specs:
- filename: bunny-net-stream-webhooks-asyncapi.yml
  format: yaml
  label: Bunny.net Stream Webhooks
  slug: stream-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/bunny-net/asyncapi/bunny-net-stream-webhooks-asyncapi.yml
- filename: bunny-net-countries-api-openapi.yml
  format: yaml
  label: Bunny.net Countries API
  slug: bunny-net-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-countries-api-openapi.yml
- filename: bunny-net-pullzones-api-openapi.yml
  format: yaml
  label: Bunny.net PullZones API
  slug: bunny-net-pullzones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-pullzones-api-openapi.yml
- filename: bunny-net-purge-api-openapi.yml
  format: yaml
  label: Bunny.net Purge API
  slug: bunny-net-purge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-purge-api-openapi.yml
- filename: bunny-net-statistics-api-openapi.yml
  format: yaml
  label: Bunny.net Statistics API
  slug: bunny-net-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-statistics-api-openapi.yml
- filename: bunny-net-api-keys-api-openapi.yml
  format: yaml
  label: Bunny.net API Keys API
  slug: bunny-net-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-api-keys-api-openapi.yml
- filename: bunny-net-dns-zones-api-openapi.yml
  format: yaml
  label: Bunny.net DNS Zones API
  slug: bunny-net-dns-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-dns-zones-api-openapi.yml
- filename: bunny-net-dns-zone-api-openapi.yml
  format: yaml
  label: Bunny.net DNS Zone API
  slug: bunny-net-dns-zone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-dns-zone-api-openapi.yml
- filename: bunny-net-pull-zone-api-openapi.yml
  format: yaml
  label: Bunny.net Pull Zone API
  slug: bunny-net-pull-zone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-pull-zone-api-openapi.yml
- filename: bunny-net-region-api-openapi.yml
  format: yaml
  label: Bunny.net Region API
  slug: bunny-net-region-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-region-api-openapi.yml
- filename: bunny-net-search-api-openapi.yml
  format: yaml
  label: Bunny.net Search API
  slug: bunny-net-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-search-api-openapi.yml
- filename: bunny-net-storage-zone-api-openapi.yml
  format: yaml
  label: Bunny.net Storage Zone API
  slug: bunny-net-storage-zone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-storage-zone-api-openapi.yml
- filename: bunny-net-stream-video-library-api-openapi.yml
  format: yaml
  label: Bunny.net Stream Video Library API
  slug: bunny-net-stream-video-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-stream-video-library-api-openapi.yml
- filename: bunny-net-user-api-openapi.yml
  format: yaml
  label: Bunny.net User API
  slug: bunny-net-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bunny-net/openapi/bunny-net-user-api-openapi.yml
consequence_counts:
  read: 39
  safety-critical: 12
  write: 75
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 12
kind: agentic-access
layout: agentic-access
method: generated
name: Bunny.net Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dnszone/{id}/disableDNSSEC
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /dnszone/{id}/dnssec
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /pullzone/{id}/resetSecurityKey
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /pullzone/{id}/resetTokenKey
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /storagezone/resetReadOnlyPassword
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /storagezone/{id}/resetPassword
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /storagezone/{id}/resetPassword
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /storagezone/{id}/resetReadOnlyPassword
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /videolibrary/resetApiKey
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /videolibrary/resetReadOnlyApiKey
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /videolibrary/{id}/resetApiKey
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /videolibrary/{id}/resetReadOnlyApiKey
operation_count: 126
overview: 'Bunny.net exposes 126 API operations that an AI agent could call, of which 87 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 39 read, 75 write, and 12 safety-critical.


  12 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bunny.net
provider_slug: bunny-net
slug: bunny-net-agentic-access
source_filename: bunny-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/bunny-net-api-keys-api-openapi.yml, openapi/bunny-net-billing-api-openapi.yml,\n  openapi/bunny-net-countries-api-openapi.yml, openapi/bunny-net-dns-zone-api-openapi.yml, openapi/bunny-net-dns-zones-api-openapi.yml,\n  openapi/bunny-net-pull-zone-api-openapi.yml, openapi/bunny-net-pullzones-api-openapi.yml,\n  openapi/bunny-net-purge-api-openapi.yml, openapi/bunny-net-region-api-openapi.yml, openapi/bunny-net-regions-api-openapi.yml,\n  openapi/bunny-net-search-api-openapi.yml, openapi/bunny-net-statistics-api-openapi.yml, openapi/bunny-net-storage-zone-api-openapi.yml,\n  openapi/bunny-net-storagezones-api-openapi.yml, openapi/bunny-net-stream-api-openapi.yml,\n  openapi/bunny-net-stream-video-library-api-openapi.yml, openapi/bunny-net-user-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API\
  \ to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 126\n  by_action_class:\n    connected: 39\n    acting: 87\n  by_consequence:\n    read: 39\n    write: 75\n    safety-critical: 12\n  human_in_the_loop_required: 12\noperations:\n- path: /apikey\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing\n  method: get\n  operationId: getBilling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/summary\n  method: get\n  operationId: getBillingSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/paymentRequests\n  method: get\n  operationId:\
  \ getPaymentRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /countries\n  method: get\n  operationId: getCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dnszone\n  method: get\n  operationId: DnsZonePublic_Index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dnszone\n  method: post\n  operationId: DnsZonePublic_Add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{id}\n  method: get\n  operationId: DnsZonePublic_Index2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dnszone/{id}\n  method: post\n  operationId: DnsZonePublic_Update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /dnszone/{id}\n  method: delete\n  operationId: DnsZonePublic_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{id}/export\n  method: get\n  operationId: DnsZonePublic_Export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dnszone/checkavailability\n  method: post\n  operationId: DnsZonePublic_CheckAvailability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{zoneId}/records/{id}\n  method: post\n  operationId: DnsZonePublic_UpdateRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{zoneId}/records/{id}\n  method: delete\n  operationId: DnsZonePublic_DeleteRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{zoneId}/import\n  method: post\n  operationId: DnsZonePublic_Import\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{zoneId}/certificate/issue\n  method: post\n  operationId: DnsZonePublic_IssueWildcardCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{zoneId}/records\n  method: put\n  operationId: DnsZonePublic_AddRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{id}/statistics\n  method: get\n  operationId: DnsZonePublic_Statistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dnszone/{zoneId}/records/scan\n  method: get\n  operationId: TriggerDnsZoneRecordScan_GetLatestScan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dnszone/records/scan\n  method: post\n  operationId: TriggerDnsZoneRecordScan_TriggerScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{id}/dnssec\n  method: post\n  operationId: ManageDnsZoneDnsSecEndpoint_EnableDnsSecDnsZone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{id}/dnssec\n  method: delete\n  operationId: ManageDnsZoneDnsSecEndpoint_DisableDnsSecDnsZone\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - SubuserAPIDns\n    - SubuserAPIManage\n    - SubuserDns\n    - SubuserManage\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dnszone\n  method: get\n  operationId: listDnsZones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dnszone\n  method: post\n  operationId: addDnsZone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{id}\n  method: get\n  operationId: getDnsZone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dnszone/{id}\n  method: post\n  operationId: updateDnsZone\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{id}\n  method: delete\n  operationId: deleteDnsZone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{id}/records\n  method: post\n  operationId: addDnsRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{id}/records/{recordId}\n  method: post\n  operationId: updateDnsRecord\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{id}/records/{recordId}\n  method: delete\n  operationId: deleteDnsRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dnszone/{id}/enableDNSSEC\n  method: post\n  operationId: enableDnssec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /dnszone/{id}/disableDNSSEC\n  method: post\n  operationId: disableDnssec\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /pullzone\n  method: get\n  operationId: PullZonePublic_Index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pullzone\n  method: post\n  operationId: PullZonePublic_Add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n  \
  \  - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}\n  method: get\n  operationId: PullZonePublic_Index2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pullzone/{id}\n  method: post\n  operationId: PullZonePublic_UpdatePullZone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}\n  method: delete\n  operationId: PullZonePublic_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{pullZoneId}/originshield/queuestatistics\n  method: get\n  operationId: PullZonePublic_OriginShieldConcurrencyStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /pullzone/{pullZoneId}/safehop/statistics\n  method: get\n  operationId: PullZonePublic_SafeHopStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pullzone/{pullZoneId}/optimizer/statistics\n  method: get\n  operationId: PullZonePublic_OptimizerStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pullzone/loadFreeCertificate\n  method: get\n  operationId: PullZonePublic_LoadFreeCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pullzone/{pullZoneId}/edgerules/addOrUpdate\n  method: post\n  operationId: PullZonePublic_AddEdgeRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{pullZoneId}/edgerules/{edgeRuleId}/setEdgeRuleEnabled\n  method: post\n  operationId: PullZonePublic_SetEdgeRuleEnabled\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n\
  \    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/updatePrivateKeyType\n  method: post\n  operationId: PullZonePublic_UpdatePrivateKeyType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/purgeCache\n  method: post\n  operationId: PullZonePublic_PurgeCachePostByTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n\
  \    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/checkavailability\n  method: post\n  operationId: PullZonePublic_CheckAvailability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/addCertificate\n  method: post\n  operationId: PullZonePublic_AddCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/addHostname\n  method: post\n  operationId: PullZonePublic_AddHostname\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/setForceSSL\n  method: post\n  operationId: PullZonePublic_SetForceSSL\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/resetSecurityKey\n  method: post\n  operationId: PullZonePublic_ResetSecurityKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /pullzone/{id}/addAllowedReferrer\n  method: post\n  operationId: PullZonePublic_AddAllowedReferrer\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/removeAllowedReferrer\n  method: post\n  operationId: PullZonePublic_RemoveAllowedReferrer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/addBlockedReferrer\n  method: post\n  operationId: PullZonePublic_AddBlockedReferrer\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/removeBlockedReferrer\n  method: post\n  operationId: PullZonePublic_RemoveBlockedReferrer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/addBlockedIp\n  method: post\n  operationId:\
  \ PullZonePublic_AddBlockedIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/removeBlockedIp\n  method: post\n  operationId: PullZonePublic_RemoveBlockedIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{pullZoneId}/edgerules/{edgeRuleId}\n\
  \  method: delete\n  operationId: PullZonePublic_DeleteEdgeRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/removeCertificate\n  method: delete\n  operationId: PullZonePublic_RemoveCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /pullzone/{id}/removeHostname\n  method: delete\n  operationId: PullZonePublic_RemoveHostname\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIPullZones\n    - SubuserManage\n    - SubuserPullZones\n    - User\n    - UserApi\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone\n  method: get\n  operationId: listPullZones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pullzone\n  method: post\n  operationId: addPullZone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}\n  method: get\n  operationId: getPullZone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pullzone/{id}\n  method: post\n  operationId: updatePullZone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}\n  method: delete\n  operationId: deletePullZone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/purgeCache\n\
  \  method: post\n  operationId: purgePullZoneCache\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/addAllowedReferer\n  method: post\n  operationId: addAllowedReferer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/removeAllowedReferer\n  method: post\n  operationId: removeAllowedReferer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/addBlockedIP\n  method: post\n  operationId: addBlockedIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/removeBlockedIP\n  method: post\n  operationId: removeBlockedIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/addCustomCertificate\n  method: post\n  operationId: addCustomCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/addCustomHostname\n  method: post\n  operationId: addCustomHostname\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/removeCustomHostname\n  method: post\n  operationId: removeCustomHostname\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/setForceSSL\n  method: post\n  operationId: setForceSsl\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pullzone/{id}/resetTokenKey\n  method: post\n  operationId: resetTokenKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /purge\n  method: post\n  operationId: purgeUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /region\n\
  \  method: get\n  operationId: RegionPublic_Index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Subuser\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /region\n  method: get\n  operationId: listRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: SearchPublic_GlobalSearchEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubuserAPIManage\n    - SubuserManage\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statistics\n  method: get\n  operationId: getStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statistics/optimizer\n\
  \  method: get\n  operationId: getOptimizerStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statistics/safehop\n  method: get\n  operationId: getSafehopStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /storagezone\n  method: get\n  operationId: StorageZonePublic_Index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubuserAPIManage\n    - SubuserAPIStorage\n    - SubuserManage\n    - SubuserStorage\n    - User\n    - UserApi\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (49 KB total) ---\n# Full source: https://artifacts.apis.io/bunny-net/agentic-access/bunny-net-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/bunny-net/agentic-access/bunny-net-agentic-access.yml
summary_line: 126 operations · 87 acting · 12 human-in-the-loop
tags:
- CDN
- Edge
- Video
- Storage
- DNS
- WAF
- Edge Compute
- Image Optimization
---
