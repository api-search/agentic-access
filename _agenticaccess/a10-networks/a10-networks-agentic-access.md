---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 7
api_specs:
- filename: a10-networks-authentication-api-openapi.yml
  format: yaml
  label: A10 Networks Authentication API
  slug: a10-networks-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-authentication-api-openapi.yml
- filename: a10-networks-slb-health-monitor-api-openapi.yml
  format: yaml
  label: A10 Networks SLB Health Monitor API
  slug: a10-networks-slb-health-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-slb-health-monitor-api-openapi.yml
- filename: a10-networks-slb-server-api-openapi.yml
  format: yaml
  label: A10 Networks SLB Server API
  slug: a10-networks-slb-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-slb-server-api-openapi.yml
- filename: a10-networks-slb-service-group-api-openapi.yml
  format: yaml
  label: A10 Networks SLB Service Group API
  slug: a10-networks-slb-service-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-slb-service-group-api-openapi.yml
- filename: a10-networks-slb-virtual-server-api-openapi.yml
  format: yaml
  label: A10 Networks SLB Virtual Server API
  slug: a10-networks-slb-virtual-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a10-networks/openapi/a10-networks-slb-virtual-server-api-openapi.yml
consequence_counts:
  read: 7
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: A10 Networks Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'A10 Networks exposes 19 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: A10 Networks
provider_slug: a10-networks
slug: a10-networks-agentic-access
source_filename: a10-networks-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/a10-networks-authentication-api-openapi.yml, openapi/a10-networks-slb-health-monitor-api-openapi.yml,\n  openapi/a10-networks-slb-server-api-openapi.yml, openapi/a10-networks-slb-service-group-api-openapi.yml,\n  openapi/a10-networks-slb-virtual-server-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    acting: 12\n    connected: 7\n  by_consequence:\n    write: 12\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /axapi/v3/auth\n  method: post\n  operationId: signOnToAcos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /axapi/v3/logoff\n  method: post\n  operationId: signOffFromAcos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /axapi/v3/health/monitor\n  method: get\n  operationId: listHealthMonitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /axapi/v3/health/monitor\n  method: post\n  operationId: createHealthMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /axapi/v3/slb/server\n  method: get\n  operationId: listServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /axapi/v3/slb/server\n  method: post\n  operationId: createServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /axapi/v3/slb/server/{name}\n  method: get\n  operationId: getServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /axapi/v3/slb/server/{name}\n  method: put\n  operationId: updateServer\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /axapi/v3/slb/server/{name}\n  method: delete\n  operationId: deleteServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /axapi/v3/slb/service-group\n  method: get\n  operationId: listServiceGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /axapi/v3/slb/service-group\n  method: post\n  operationId: createServiceGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /axapi/v3/slb/service-group/{name}\n  method: get\n  operationId: getServiceGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /axapi/v3/slb/service-group/{name}\n  method: put\n  operationId: updateServiceGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /axapi/v3/slb/service-group/{name}\n  method: delete\n  operationId: deleteServiceGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /axapi/v3/slb/virtual-server\n  method: get\n  operationId: listVirtualServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /axapi/v3/slb/virtual-server\n  method: post\n  operationId: createVirtualServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /axapi/v3/slb/virtual-server/{name}\n  method: get\n  operationId: getVirtualServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /axapi/v3/slb/virtual-server/{name}\n  method: put\n  operationId: updateVirtualServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /axapi/v3/slb/virtual-server/{name}\n  method: delete\n  operationId: deleteVirtualServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/a10-networks/agentic-access/a10-networks-agentic-access.yml
summary_line: 19 operations · 12 acting
tags:
- Application Delivery
- Load Balancing
- DDoS Protection
- Application Delivery Controller
- Network Security
- Web Application Firewall
- SSL Decryption
- CGNAT
- Cybersecurity
- Infrastructure
- Kubernetes
- Terraform
- Ansible
- REST API
- Networking
---
