---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 22
api_specs:
- filename: tailscale-devices-api-openapi.yml
  format: yaml
  label: Tailscale Devices API
  slug: tailscale-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-devices-api-openapi.yml
- filename: tailscale-dns-api-openapi.yml
  format: yaml
  label: Tailscale DNS API
  slug: tailscale-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-dns-api-openapi.yml
- filename: tailscale-invites-api-openapi.yml
  format: yaml
  label: Tailscale Invites API
  slug: tailscale-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-invites-api-openapi.yml
- filename: tailscale-keys-api-openapi.yml
  format: yaml
  label: Tailscale Keys API
  slug: tailscale-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-keys-api-openapi.yml
- filename: tailscale-logging-api-openapi.yml
  format: yaml
  label: Tailscale Logging API
  slug: tailscale-logging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-logging-api-openapi.yml
- filename: tailscale-policy-api-openapi.yml
  format: yaml
  label: Tailscale Policy API
  slug: tailscale-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-policy-api-openapi.yml
- filename: tailscale-tailnet-api-openapi.yml
  format: yaml
  label: Tailscale Tailnet API
  slug: tailscale-tailnet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tailscale/openapi/tailscale-tailnet-api-openapi.yml
consequence_counts:
  read: 22
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tailscale Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 47
overview: 'Tailscale exposes 47 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 25 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tailscale
provider_slug: tailscale
slug: tailscale-agentic-access
source_filename: tailscale-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/tailscale-devices-api-openapi.yml, openapi/tailscale-dns-api-openapi.yml, openapi/tailscale-invites-api-openapi.yml,\n  openapi/tailscale-keys-api-openapi.yml, openapi/tailscale-logging-api-openapi.yml, openapi/tailscale-policy-api-openapi.yml,\n  openapi/tailscale-tailnet-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    connected: 22\n    acting: 25\n  by_consequence:\n    read: 22\n    write: 25\n  human_in_the_loop_required: 0\noperations:\n- path: /tailnet/{tailnet}/devices\n  method: get\n  operationId: listTailnetDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/device-attributes\n  method: get\n  operationId: listTailnetDeviceAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /device/{deviceId}\n  method: get\n  operationId: getDevice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /device/{deviceId}\n  method: delete\n  operationId: deleteDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/{deviceId}/expire\n  method: post\n  operationId: expireDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/{deviceId}/routes\n  method: get\n  operationId: getDeviceRoutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /device/{deviceId}/routes\n  method: post\n  operationId: setDeviceRoutes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/{deviceId}/authorized\n  method: post\n  operationId: authorizeDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/{deviceId}/name\n  method: post\n  operationId: setDeviceName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/{deviceId}/tags\n  method: post\n  operationId: setDeviceTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/{deviceId}/key\n  method: post\n  operationId: setDeviceKey\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/{deviceId}/ip\n  method: post\n  operationId: setDeviceIp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/{deviceId}/attributes\n  method: get\n  operationId: getDeviceAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /device/{deviceId}/attributes/{attributeKey}\n  method: post\n  operationId: setDeviceAttribute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/{deviceId}/attributes/{attributeKey}\n  method: delete\n  operationId: deleteDeviceAttribute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tailnet/{tailnet}/dns/nameservers\n  method: get\n  operationId: getDnsNameservers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/dns/nameservers\n  method: post\n  operationId: setDnsNameservers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tailnet/{tailnet}/dns/preferences\n  method: get\n  operationId: getDnsPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/dns/preferences\n  method: post\n  operationId: setDnsPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tailnet/{tailnet}/dns/searchpaths\n  method: get\n  operationId: getDnsSearchPaths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/dns/searchpaths\n  method: post\n  operationId: setDnsSearchPaths\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device/{deviceId}/device-invites\n  method: get\n  operationId: listDeviceInvitesForDevice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /device/{deviceId}/device-invites\n  method: post\n  operationId: createDeviceInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /tailnet/{tailnet}/user-invites\n  method: get\n  operationId: listUserInvites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/user-invites\n  method: post\n  operationId: createUserInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user-invites/{userInviteId}\n  method: get\n  operationId: getUserInvite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user-invites/{userInviteId}\n  method: delete\n  operationId: deleteUserInvite\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user-invites/{userInviteId}/resend\n  method: post\n  operationId: resendUserInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device-invites/{deviceInviteId}\n  method: get\n  operationId: getDeviceInvite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /device-invites/{deviceInviteId}\n  method: delete\n  operationId: deleteDeviceInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device-invites/{deviceInviteId}/resend\n  method: post\n  operationId: resendDeviceInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /device-invites/-/accept\n  method: post\n  operationId: acceptDeviceInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tailnet/{tailnet}/keys\n  method: get\n  operationId: listKeys\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tailnet/{tailnet}/keys/{keyId}\n  method: get\n  operationId: getKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/keys/{keyId}\n  method: delete\n  operationId: deleteKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tailnet/{tailnet}/logging/configuration\n  method: get\n  operationId: getConfigurationLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/logging/network\n  method: get\n  operationId: getNetworkLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/logging/{logType}/stream\n  method: get\n  operationId: getLogStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/logging/{logType}/stream\n  method: post\n  operationId: setLogStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tailnet/{tailnet}/logging/{logType}/stream\n  method: delete\n  operationId: deleteLogStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tailnet/{tailnet}/logging/{logType}/stream/status\n  method: get\n  operationId: getLogStreamStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/acl\n  method: get\n  operationId: getAclPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /tailnet/{tailnet}/acl\n  method: post\n  operationId: setAclPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tailnet/{tailnet}/acl/validate\n  method: post\n  operationId: validateAclPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/devices\n  method: get\n  operationId: listTailnetDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tailnet/{tailnet}/device-attributes\n  method: get\n  operationId: listTailnetDeviceAttributes\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tailscale/agentic-access/tailscale-agentic-access.yml
summary_line: 47 operations · 25 acting
tags:
- VPN
- Mesh Networking
- Wire Guard
- Zero Trust
- Networking
- Identity
---
