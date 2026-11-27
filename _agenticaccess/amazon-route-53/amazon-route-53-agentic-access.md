---
acting_count: 33
action_class_counts:
  acting: 33
  connected: 42
api_specs:
- filename: amazon-route-53-health-checks-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Health Checks API
  slug: amazon-route-53-health-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-health-checks-api-openapi.yml
- filename: amazon-route-53-hosted-zones-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Hosted Zones API
  slug: amazon-route-53-hosted-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-hosted-zones-api-openapi.yml
- filename: amazon-route-53-resource-record-sets-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Resource Record Sets API
  slug: amazon-route-53-resource-record-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-resource-record-sets-api-openapi.yml
- filename: amazon-route-53-cidrcollection-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Route 53 Cidrcollection API
  slug: amazon-route-53-cidrcollection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-cidrcollection-api-openapi.yml
- filename: amazon-route-53-delegationset-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Route 53 Delegationset API
  slug: amazon-route-53-delegationset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-delegationset-api-openapi.yml
- filename: amazon-route-53-operations-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Route 53 Operations API
  slug: amazon-route-53-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-operations-api-openapi.yml
- filename: amazon-route-53-queryloggingconfig-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Route 53 Queryloggingconfig API
  slug: amazon-route-53-queryloggingconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-queryloggingconfig-api-openapi.yml
- filename: amazon-route-53-tags-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Route 53 Tags API
  slug: amazon-route-53-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-tags-api-openapi.yml
- filename: amazon-route-53-trafficpolicy-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Route 53 Trafficpolicy API
  slug: amazon-route-53-trafficpolicy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-trafficpolicy-api-openapi.yml
- filename: amazon-route-53-trafficpolicyinstance-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Route 53 Trafficpolicyinstance API
  slug: amazon-route-53-trafficpolicyinstance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-trafficpolicyinstance-api-openapi.yml
- filename: amazon-route-53-domain-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Route 53 Domain API
  slug: amazon-route-53-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-domain-api-openapi.yml
- filename: amazon-route-53-domain-transfer-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Route 53 Domain Transfer API
  slug: amazon-route-53-domain-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-domain-transfer-api-openapi.yml
- filename: amazon-route-53-profile-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Route 53 Profile API
  slug: amazon-route-53-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-profile-api-openapi.yml
- filename: amazon-route-53-profileassociation-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Route 53 Profileassociation API
  slug: amazon-route-53-profileassociation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-profileassociation-api-openapi.yml
- filename: amazon-route-53-profileresourceassociation-api-openapi.yml
  format: yaml
  label: Amazon Route 53 Route 53 Profileresourceassociation API
  slug: amazon-route-53-profileresourceassociation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-route-53/openapi/amazon-route-53-profileresourceassociation-api-openapi.yml
consequence_counts:
  read: 42
  safety-critical: 1
  write: 32
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Route 53 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /2013-04-01/hostedzone/{HostedZoneId}/disable-dnssec
operation_count: 75
overview: 'Amazon Route 53 exposes 75 API operations that an AI agent could call, of which 33 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read, 32 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Route 53
provider_slug: amazon-route-53
slug: amazon-route-53-agentic-access
source_filename: amazon-route-53-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-route-53-cidrcollection-api-openapi.yml, openapi/amazon-route-53-delegationset-api-openapi.yml,\n  openapi/amazon-route-53-health-checks-api-openapi.yml, openapi/amazon-route-53-hosted-zones-api-openapi.yml,\n  openapi/amazon-route-53-operations-api-openapi.yml, openapi/amazon-route-53-queryloggingconfig-api-openapi.yml,\n  openapi/amazon-route-53-resource-record-sets-api-openapi.yml, openapi/amazon-route-53-tags-api-openapi.yml,\n  openapi/amazon-route-53-trafficpolicy-api-openapi.yml, openapi/amazon-route-53-trafficpolicyinstance-api-openapi.yml,\n  openapi/amazon-route-53-trafficpolicyinstances-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 75\n  by_action_class:\n\
  \    acting: 33\n    connected: 42\n  by_consequence:\n    write: 32\n    read: 42\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /2013-04-01/cidrcollection/{Id}\n  method: post\n  operationId: ChangeCidrCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/cidrcollection/{Id}\n  method: delete\n  operationId: DeleteCidrCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/cidrcollection\n  method: post\n  operationId: CreateCidrCollection\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/cidrcollection\n  method: get\n  operationId: ListCidrCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/cidrcollection/{CollectionId}\n  method: get\n  operationId: ListCidrLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/delegationset\n  method: post\n  operationId: CreateReusableDelegationSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/delegationset\n  method: get\n  operationId: ListReusableDelegationSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/delegationset/{Id}\n  method: delete\n  operationId: DeleteReusableDelegationSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/delegationset/{Id}\n  method: get\n  operationId: GetReusableDelegationSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/healthcheck\n\
  \  method: post\n  operationId: CreateHealthCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/healthcheck\n  method: get\n  operationId: ListHealthChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/healthcheck/{HealthCheckId}\n  method: delete\n  operationId: DeleteHealthCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/healthcheck/{HealthCheckId}\n  method: get\n  operationId:\
  \ GetHealthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/healthcheck/{HealthCheckId}\n  method: post\n  operationId: UpdateHealthCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/hostedzone\n  method: post\n  operationId: CreateHostedZone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/hostedzone\n  method: get\n  operationId: ListHostedZones\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/hostedzone/{Id}\n  method: delete\n  operationId: DeleteHostedZone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/hostedzone/{Id}\n  method: get\n  operationId: GetHostedZone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/hostedzone/{Id}\n  method: post\n  operationId: UpdateHostedZoneComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/keysigningkey/{HostedZoneId}/{Name}/activate\n  method: post\n  operationId: ActivateKeySigningKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/hostedzone/{HostedZoneId}/associatevpc\n  method: post\n  operationId: AssociateVPCWithHostedZone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/keysigningkey\n  method: post\n  operationId: CreateKeySigningKey\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/keysigningkey/{HostedZoneId}/{Name}\n  method: delete\n  operationId: DeleteKeySigningKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/trafficpolicies\n  method: get\n  operationId: ListTrafficPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/hostedzone/{HostedZoneId}/authorizevpcassociation\n  method: post\n  operationId: CreateVPCAssociationAuthorization\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/hostedzone/{HostedZoneId}/authorizevpcassociation\n  method: get\n  operationId: ListVPCAssociationAuthorizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/keysigningkey/{HostedZoneId}/{Name}/deactivate\n  method: post\n  operationId: DeactivateKeySigningKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/hostedzone/{HostedZoneId}/deauthorizevpcassociation\n\
  \  method: post\n  operationId: DeleteVPCAssociationAuthorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/hostedzone/{HostedZoneId}/disable-dnssec\n  method: post\n  operationId: DisableHostedZoneDNSSEC\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /2013-04-01/hostedzone/{HostedZoneId}/disassociatevpc\n  method: post\n  operationId: DisassociateVPCFromHostedZone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/hostedzone/{HostedZoneId}/enable-dnssec\n  method: post\n  operationId: EnableHostedZoneDNSSEC\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/accountlimit/{Type}\n  method: get\n  operationId: GetAccountLimit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/change/{Id}\n  method: get\n  operationId: GetChange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /2013-04-01/checkeripranges\n  method: get\n  operationId: GetCheckerIpRanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/hostedzone/{HostedZoneId}/dnssec\n  method: get\n  operationId: GetDNSSEC\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/geolocation\n  method: get\n  operationId: GetGeoLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/healthcheckcount\n  method: get\n  operationId: GetHealthCheckCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/healthcheck/{HealthCheckId}/lastfailurereason\n\
  \  method: get\n  operationId: GetHealthCheckLastFailureReason\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/healthcheck/{HealthCheckId}/status\n  method: get\n  operationId: GetHealthCheckStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/hostedzonecount\n  method: get\n  operationId: GetHostedZoneCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/hostedzonelimit/{HostedZoneId}/{Type}\n  method: get\n  operationId: GetHostedZoneLimit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/reusabledelegationsetlimit/{DelegationSetId}/{Type}\n\
  \  method: get\n  operationId: GetReusableDelegationSetLimit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/trafficpolicyinstancecount\n  method: get\n  operationId: GetTrafficPolicyInstanceCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/cidrcollection/{CollectionId}/cidrblocks\n  method: get\n  operationId: ListCidrBlocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/geolocations\n  method: get\n  operationId: ListGeoLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/hostedzonesbyname\n  method: get\n\
  \  operationId: ListHostedZonesByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/hostedzonesbyvpc\n  method: get\n  operationId: ListHostedZonesByVPC\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/trafficpolicies/{Id}/versions\n  method: get\n  operationId: ListTrafficPolicyVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/testdnsanswer\n  method: get\n  operationId: TestDNSAnswer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/hostedzone/{HostedZoneId}/features\n  method: post\n  operationId: UpdateHostedZoneFeatures\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/queryloggingconfig\n  method: post\n  operationId: CreateQueryLoggingConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/queryloggingconfig\n  method: get\n  operationId: ListQueryLoggingConfigs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/queryloggingconfig/{Id}\n  method: delete\n  operationId: DeleteQueryLoggingConfig\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/queryloggingconfig/{Id}\n  method: get\n  operationId: GetQueryLoggingConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/hostedzone/{HostedZoneId}/rrset\n  method: post\n  operationId: ChangeResourceRecordSets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/hostedzone/{HostedZoneId}/rrset\n  method: get\n  operationId: ListResourceRecordSets\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/tags/{ResourceType}/{ResourceId}\n  method: post\n  operationId: ChangeTagsForResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/tags/{ResourceType}/{ResourceId}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/tags/{ResourceType}\n  method: post\n  operationId: ListTagsForResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /2013-04-01/trafficpolicy\n  method: post\n  operationId: CreateTrafficPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/trafficpolicy/{Id}\n  method: post\n  operationId: CreateTrafficPolicyVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/trafficpolicy/{Id}/{Version}\n  method: delete\n  operationId: DeleteTrafficPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/trafficpolicy/{Id}/{Version}\n  method: get\n  operationId: GetTrafficPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/trafficpolicy/{Id}/{Version}\n  method: post\n  operationId: UpdateTrafficPolicyComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/trafficpolicies\n  method: get\n  operationId: ListTrafficPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/trafficpolicyinstance\n\
  \  method: post\n  operationId: CreateTrafficPolicyInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/trafficpolicyinstance/{Id}\n  method: delete\n  operationId: DeleteTrafficPolicyInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/trafficpolicyinstance/{Id}\n  method: get\n  operationId: GetTrafficPolicyInstance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/trafficpolicyinstance/{Id}\n\
  \  method: post\n  operationId: UpdateTrafficPolicyInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /2013-04-01/trafficpolicyinstances\n  method: get\n  operationId: ListTrafficPolicyInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/trafficpolicyinstances/hostedzone\n  method: get\n  operationId: ListTrafficPolicyInstancesByHostedZone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/trafficpolicyinstances/trafficpolicy\n  method: get\n  operationId: ListTrafficPolicyInstancesByPolicy\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/trafficpolicyinstances\n  method: get\n  operationId: ListTrafficPolicyInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/trafficpolicyinstances/hostedzone\n  method: get\n  operationId: ListTrafficPolicyInstancesByHostedZone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /2013-04-01/trafficpolicyinstances/trafficpolicy\n  method: get\n  operationId: ListTrafficPolicyInstancesByPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-route-53/agentic-access/amazon-route-53-agentic-access.yml
summary_line: 75 operations · 33 acting · 1 human-in-the-loop
tags:
- Amazon Web Services
- DNS
- Domain Registration
- Health Checks
- Routing
---
