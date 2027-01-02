---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 11
api_specs:
- filename: mandiant-projects-api-openapi.yml
  format: yaml
  label: Mandiant Projects API
  slug: mandiant-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mandiant/openapi/mandiant-projects-api-openapi.yml
consequence_counts:
  read: 11
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mandiant Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Mandiant exposes 22 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mandiant
provider_slug: mandiant
slug: mandiant-agentic-access
source_filename: mandiant-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/mandiant-projects-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    acting: 11\n    connected: 11\n  by_consequence:\n    write: 11\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /v1beta/projects/{projectsId}:generateOrgProfile\n  method: post\n  operationId: threatintelligence.projects.generateOrgProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1beta/projects/{projectsId}/findings\n  method: get\n  operationId: threatintelligence.projects.findings.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta/projects/{projectsId}/findings:search\n  method: get\n  operationId: threatintelligence.projects.findings.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta/projects/{projectsId}/findings/{findingsId}\n  method: get\n  operationId: threatintelligence.projects.findings.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1beta/projects/{projectsId}/configurations/{configurationsId}\n  method: get\n  operationId: threatintelligence.projects.configurations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta/projects/{projectsId}/configurations\n  method: get\n  operationId: threatintelligence.projects.configurations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta/projects/{projectsId}/configurations:upsert\n  method: post\n  operationId: threatintelligence.projects.configurations.upsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n   \
  \ - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1beta/projects/{projectsId}/configurations/{configurationsId}/revisions\n  method: get\n  operationId: threatintelligence.projects.configurations.revisions.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta/projects/{projectsId}/alerts/{alertsId}:notActionable\n  method: post\n  operationId: threatintelligence.projects.alerts.notActionable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1beta/projects/{projectsId}/alerts:enumerateFacets\n  method: get\n  operationId: threatintelligence.projects.alerts.enumerateFacets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta/projects/{projectsId}/alerts/{alertsId}:read\n  method: post\n  operationId: threatintelligence.projects.alerts.read\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1beta/projects/{projectsId}/alerts/{alertsId}:triage\n\
  \  method: post\n  operationId: threatintelligence.projects.alerts.triage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1beta/projects/{projectsId}/alerts/{alertsId}:duplicate\n  method: post\n  operationId: threatintelligence.projects.alerts.duplicate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1beta/projects/{projectsId}/alerts/{alertsId}:resolve\n  method: post\n  operationId:\
  \ threatintelligence.projects.alerts.resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1beta/projects/{projectsId}/alerts/{alertsId}:trackExternally\n  method: post\n  operationId: threatintelligence.projects.alerts.trackExternally\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1beta/projects/{projectsId}/alerts/{alertsId}:escalate\n  method: post\n  operationId: threatintelligence.projects.alerts.escalate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1beta/projects/{projectsId}/alerts/{alertsId}:falsePositive\n  method: post\n  operationId: threatintelligence.projects.alerts.falsePositive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1beta/projects/{projectsId}/alerts/{alertsId}:getPassword\n  method: get\n  operationId: threatintelligence.projects.alerts.getPassword\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta/projects/{projectsId}/alerts/{alertsId}:benign\n  method: post\n  operationId: threatintelligence.projects.alerts.benign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1beta/projects/{projectsId}/alerts/{alertsId}\n  method: get\n  operationId: threatintelligence.projects.alerts.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1beta/projects/{projectsId}/alerts\n  method: get\n  operationId: threatintelligence.projects.alerts.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1beta/projects/{projectsId}/alerts/{alertsId}/documents/{documentsId}\n  method: get\n  operationId: threatintelligence.projects.alerts.documents.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mandiant/agentic-access/mandiant-agentic-access.yml
summary_line: 22 operations · 11 acting
tags:
- Company
- Security
- Threat Intelligence
- Cybersecurity
- Incident Response
- Attack Surface Management
- Vulnerability Intelligence
- Malware
- Google Cloud
---
