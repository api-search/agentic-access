---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 1
api_specs:
- filename: microsoft-azure-notification-hubs-hubs-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Hubs API
  slug: microsoft-azure-notification-hubs-hubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-hubs-api-openapi.yml
- filename: microsoft-azure-notification-hubs-namespaces-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Namespaces API
  slug: microsoft-azure-notification-hubs-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-namespaces-api-openapi.yml
- filename: microsoft-azure-notification-hubs-operations-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Operations API
  slug: microsoft-azure-notification-hubs-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-operations-api-openapi.yml
- filename: microsoft-azure-notification-hubs-private-link-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Private Link API
  slug: microsoft-azure-notification-hubs-private-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-private-link-api-openapi.yml
consequence_counts:
  physical: 1
  read: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Azure Notification Hubs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /{hub}/messages
operation_count: 5
overview: 'Azure Notification Hubs exposes 5 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Azure Notification Hubs
provider_slug: microsoft-azure-notification-hubs
slug: microsoft-azure-notification-hubs-agentic-access
source_filename: microsoft-azure-notification-hubs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/microsoft-azure-notification-hubs-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 4\n    connected: 1\n  by_consequence:\n    physical: 1\n    read: 1\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /{hub}/messages\n  method: post\n  operationId: sendNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{hub}/registrations\n\
  \  method: get\n  operationId: listRegistrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{hub}/registrations\n  method: post\n  operationId: createRegistration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{hub}/installations/{id}\n  method: put\n  operationId: createOrUpdateInstallation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{hub}/installations/{id}\n  method: delete\n  operationId: deleteInstallation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-notification-hubs/agentic-access/microsoft-azure-notification-hubs-agentic-access.yml
summary_line: 5 operations · 4 acting
tags:
- Cross-Platform
- Messaging
- Mobile
- Notification
- Push Notifications
---
