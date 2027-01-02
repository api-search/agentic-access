---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 11
api_specs:
- filename: google-recaptcha-projects-api-openapi.yml
  format: yaml
  label: Google reCAPTCHA Recaptcha Projects API
  slug: google-recaptcha-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-recaptcha/openapi/google-recaptcha-projects-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 2
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Google reCAPTCHA Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{projectsId}/keys/{keysId}:addIpOverride
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{projectsId}/keys/{keysId}:removeIpOverride
operation_count: 24
overview: 'Google reCAPTCHA exposes 24 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 11 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google reCAPTCHA
provider_slug: google-recaptcha
slug: google-recaptcha-agentic-access
source_filename: google-recaptcha-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-recaptcha-projects-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 13\n    connected: 11\n  by_consequence:\n    write: 11\n    read: 11\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/projects/{projectsId}/firewallpolicies\n  method: post\n  operationId: recaptchaenterprise.projects.firewallpolicies.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/firewallpolicies\n  method: get\n  operationId: recaptchaenterprise.projects.firewallpolicies.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/firewallpolicies/{firewallpoliciesId}\n  method: patch\n  operationId: recaptchaenterprise.projects.firewallpolicies.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/firewallpolicies/{firewallpoliciesId}\n  method: get\n  operationId:\
  \ recaptchaenterprise.projects.firewallpolicies.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/firewallpolicies/{firewallpoliciesId}\n  method: delete\n  operationId: recaptchaenterprise.projects.firewallpolicies.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/firewallpolicies:reorder\n  method: post\n  operationId: recaptchaenterprise.projects.firewallpolicies.reorder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/assessments/{assessmentsId}:annotate\n  method: post\n  operationId: recaptchaenterprise.projects.assessments.annotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/assessments\n  method: post\n  operationId: recaptchaenterprise.projects.assessments.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/relatedaccountgroupmemberships:search\n  method: post\n  operationId: recaptchaenterprise.projects.relatedaccountgroupmemberships.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/keys/{keysId}:removeIpOverride\n  method: post\n  operationId: recaptchaenterprise.projects.keys.removeIpOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/projects/{projectsId}/keys/{keysId}:addIpOverride\n  method: post\n  operationId: recaptchaenterprise.projects.keys.addIpOverride\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/projects/{projectsId}/keys\n  method: post\n  operationId: recaptchaenterprise.projects.keys.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/keys\n  method: get\n  operationId: recaptchaenterprise.projects.keys.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/keys/{keysId}\n  method: get\n  operationId: recaptchaenterprise.projects.keys.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/keys/{keysId}\n  method: patch\n  operationId: recaptchaenterprise.projects.keys.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/keys/{keysId}\n  method: delete\n  operationId: recaptchaenterprise.projects.keys.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/keys/{keysId}:retrieveLegacySecretKey\n  method: get\n  operationId: recaptchaenterprise.projects.keys.retrieveLegacySecretKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/projects/{projectsId}/keys/{keysId}:listIpOverrides\n  method: get\n  operationId: recaptchaenterprise.projects.keys.listIpOverrides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/keys/{keysId}/metrics\n  method: get\n  operationId: recaptchaenterprise.projects.keys.getMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/keys/{keysId}:migrate\n  method: post\n  operationId: recaptchaenterprise.projects.keys.migrate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/keys/{keysId}/policy\n  method: patch\n  operationId: recaptchaenterprise.projects.keys.updatePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/keys/{keysId}/policy\n  method: get\n  operationId: recaptchaenterprise.projects.keys.getPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/projects/{projectsId}/relatedaccountgroups\n  method: get\n  operationId: recaptchaenterprise.projects.relatedaccountgroups.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/relatedaccountgroups/{relatedaccountgroupsId}/memberships\n  method: get\n  operationId: recaptchaenterprise.projects.relatedaccountgroups.memberships.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/google-recaptcha/agentic-access/google-recaptcha-agentic-access.yml
summary_line: 24 operations · 13 acting · 2 human-in-the-loop
tags:
- Abuse Prevention
- Bot Detection
- CAPTCHA
- Fraud Prevention
- Google Cloud
- Security
---
