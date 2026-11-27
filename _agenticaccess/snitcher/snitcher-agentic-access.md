---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 15
api_specs:
- filename: snitcher-contacts-api-openapi.yml
  format: yaml
  label: Snitcher Contacts API
  slug: snitcher-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-contacts-api-openapi.yml
- filename: snitcher-custom-field-values-api-openapi.yml
  format: yaml
  label: Snitcher Custom Field Values API
  slug: snitcher-custom-field-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-custom-field-values-api-openapi.yml
- filename: snitcher-custom-fields-api-openapi.yml
  format: yaml
  label: Snitcher Custom Fields API
  slug: snitcher-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-custom-fields-api-openapi.yml
- filename: snitcher-organisations-api-openapi.yml
  format: yaml
  label: Snitcher Organisations API
  slug: snitcher-organisations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-organisations-api-openapi.yml
- filename: snitcher-segments-api-openapi.yml
  format: yaml
  label: Snitcher Segments API
  slug: snitcher-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-segments-api-openapi.yml
- filename: snitcher-sessions-api-openapi.yml
  format: yaml
  label: Snitcher Sessions API
  slug: snitcher-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-sessions-api-openapi.yml
- filename: snitcher-user-api-openapi.yml
  format: yaml
  label: Snitcher User API
  slug: snitcher-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-user-api-openapi.yml
- filename: snitcher-workspaces-api-openapi.yml
  format: yaml
  label: Snitcher Workspaces API
  slug: snitcher-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snitcher/openapi/snitcher-workspaces-api-openapi.yml
consequence_counts:
  read: 15
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Snitcher Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'Snitcher exposes 30 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Snitcher
provider_slug: snitcher
slug: snitcher-agentic-access
source_filename: snitcher-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/snitcher-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 15\n    acting: 15\n  by_consequence:\n    read: 15\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/workspaces/{workspaceUuid}/contact-credits\n  method: get\n  operationId: 9811bea2355c538b822286bba3c523c1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceUuid}/custom-fields\n  method: get\n  operationId: 13bb6fcd9e4eea5724ccf5bce9dec9d5\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceUuid}/custom-fields\n  method: post\n  operationId: 3f6fbac40b703a6d7c2613057f22415a\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceUuid}/custom-fields/{key}\n  method: get\n  operationId: cbbabd356391086c42af49195d603a32\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceUuid}/custom-fields/{key}\n  method: delete\n  operationId: 168074da175a8c48392c6e499978b822\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceUuid}/custom-fields/{key}\n  method: patch\n  operationId: 1fbaac83d80065c38e0a450f2ba82446\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceUuid}/contacts\n  method: get\n  operationId: 34f1c3648b5916d18464df748bb6ac92\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceUuid}/contacts/{contactUuid}/reveal-email\n  method: put\n  operationId: 8f5dd491c593a4c25fecf18535e88852\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceUuid}/organisations\n  method: get\n  operationId: 3fce12415d68a07de47f9e509f9e138a\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceUuid}/organisations\n  method: post\n  operationId: 855af56034d01086200d1f707a7709cb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceUuid}/organisations/{organisationUuid}\n  method: get\n  operationId: fcde6a037495a5125926648e48245aa2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/workspaces/{workspaceUuid}/organisations/{organisationUuid}/tags\n  method: post\n  operationId: 31a8ba6fa4956a561d9813768ca735be\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceUuid}/organisations/{organisationUuid}/tags\n  method: delete\n  operationId: 6744499084650b4cc95d844779e33f5e\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceUuid}/organisations/{organisationUuid}/custom-fields\n  method: get\n  operationId: 2ff65831122638ad0ce60cc7c179f6a3\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceUuid}/organisations/{organisationUuid}/custom-fields\n  method: patch\n  operationId: e5fb2f188ed4aa818684c53ace53cc62\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceUuid}/organisations/{organisationUuid}/custom-fields/{key}\n  method: put\n  operationId: aa97d2e8ecff4b324eeffa51f73a4734\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/workspaces/{workspaceUuid}/organisations/{organisationUuid}/custom-fields/{key}\n  method: delete\n  operationId: c915d426004f1bde89475e7e2682f32b\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{workspaceUuid}/segments\n  method: get\n  operationId: 1ee28e246f469f20931f2e4cd0b660fc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceUuid}/sessions\n  method: get\n  operationId: 3c1a872e427c8996e46308a4d3861551\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceUuid}/organisations/{organisationUuid}/sessions\n\
  \  method: get\n  operationId: 71efed14b0d3aaf9caea94c0602c1e34\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceUuid}/tracker-features\n  method: get\n  operationId: 339c386f6bec883c4f316fe01c09977c\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{workspaceUuid}/tracker-features\n  method: patch\n  operationId: fdea821117459e5110ba2ed18aa1c1a5\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: 74f07f8b8304a8e80da44133da925cff\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces\n  method: get\n  operationId: d181186b161c6baafaa8b23266b5e6b8\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces\n  method: post\n  operationId: 7973387b2c184e4d8e471cbe6f01e19f\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{uuid}\n  method: get\n  operationId: 141bf170f7bbb4497b6c23ef3c7fe4e7\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspaces/{uuid}\n  method: delete\n  operationId:\
  \ 63457e8e20c1fd12f8d8c4f5308ed8ec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{uuid}\n  method: patch\n  operationId: b8a67cc1b1e2cbb51c0c8883753904cb\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{uuid}/users/invite\n  method: post\n  operationId: 1fce4c8efb148c6a9b1de32a9bea0e08\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspaces/{uuid}/tags\n  method: post\n  operationId: d24647f57de8b0d7de36353b87a869eb\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/snitcher/agentic-access/snitcher-agentic-access.yml
summary_line: 30 operations · 15 acting
tags:
- Company
- Visitor Intelligence
- B2B SaaS
- Lead Generation
- Marketing Automation
---
