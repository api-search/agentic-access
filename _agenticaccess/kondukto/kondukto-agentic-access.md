---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 30
api_specs:
- filename: kondukto-authorization-managers-api-openapi.yml
  format: yaml
  label: Kondukto Authorization Managers API
  slug: kondukto-authorization-managers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-authorization-managers-api-openapi.yml
- filename: kondukto-events-api-openapi.yml
  format: yaml
  label: Kondukto Events API
  slug: kondukto-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-events-api-openapi.yml
- filename: kondukto-health-api-openapi.yml
  format: yaml
  label: Kondukto Health API
  slug: kondukto-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-health-api-openapi.yml
- filename: kondukto-labels-api-openapi.yml
  format: yaml
  label: Kondukto Labels API
  slug: kondukto-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-labels-api-openapi.yml
- filename: kondukto-products-api-openapi.yml
  format: yaml
  label: Kondukto Products API
  slug: kondukto-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-products-api-openapi.yml
- filename: kondukto-projects-api-openapi.yml
  format: yaml
  label: Kondukto Projects API
  slug: kondukto-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-projects-api-openapi.yml
- filename: kondukto-scanners-api-openapi.yml
  format: yaml
  label: Kondukto Scanners API
  slug: kondukto-scanners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-scanners-api-openapi.yml
- filename: kondukto-scans-api-openapi.yml
  format: yaml
  label: Kondukto Scans API
  slug: kondukto-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-scans-api-openapi.yml
- filename: kondukto-teams-api-openapi.yml
  format: yaml
  label: Kondukto Teams API
  slug: kondukto-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-teams-api-openapi.yml
- filename: kondukto-users-api-openapi.yml
  format: yaml
  label: Kondukto Users API
  slug: kondukto-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-users-api-openapi.yml
- filename: kondukto-vulnerabilities-api-openapi.yml
  format: yaml
  label: Kondukto Vulnerabilities API
  slug: kondukto-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-vulnerabilities-api-openapi.yml
- filename: kondukto-import-api-openapi.yml
  format: yaml
  label: Kondukto Import API
  slug: kondukto-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-import-api-openapi.yml
- filename: kondukto-screenshots-api-openapi.yml
  format: yaml
  label: Kondukto Screenshots API
  slug: kondukto-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kondukto/openapi/kondukto-screenshots-api-openapi.yml
consequence_counts:
  read: 30
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kondukto Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 58
overview: 'Kondukto exposes 58 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read and 28 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kondukto
provider_slug: kondukto
slug: kondukto-agentic-access
source_filename: kondukto-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/kondukto-authorization-managers-api-openapi.yml, openapi/kondukto-events-api-openapi.yml,\n  openapi/kondukto-health-api-openapi.yml, openapi/kondukto-import-api-openapi.yml, openapi/kondukto-labels-api-openapi.yml,\n  openapi/kondukto-products-api-openapi.yml, openapi/kondukto-projects-api-openapi.yml, openapi/kondukto-scanners-api-openapi.yml,\n  openapi/kondukto-scans-api-openapi.yml, openapi/kondukto-screenshots-api-openapi.yml, openapi/kondukto-teams-api-openapi.yml,\n  openapi/kondukto-users-api-openapi.yml, openapi/kondukto-vulnerabilities-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 58\n  by_action_class:\n    connected: 30\n    acting: 28\n  by_consequence:\n\
  \    read: 30\n    write: 28\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v2/authmans/active\n  method: get\n  operationId: get-active-auth-managers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/events/{eventID}/status\n  method: get\n  operationId: get-event-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/health/check/\n  method: get\n  operationId: health-check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /import/sast\n  method: post\n  operationId: create-a-sast-vulnerability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /import/dast\n  method: post\n  operationId: create-a-dast-vulnerability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /import/sca\n  method: post\n  operationId: create-a-sca-vulnerability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /import/pentest\n  method: post\n  operationId: create-a-pentest-vulnerability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /import/infra\n  method: post\n  operationId: create-an-infra-vulnerability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/business_unit_tags/\n  method: get\n  operationId: get-business-unit-tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/labels/\n  method: get\n  operationId: get-labels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v2/labels/\n  method: post\n  operationId: create-label\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/labels/{id}\n  method: delete\n  operationId: delete-label\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/products/\n  method: post\n  operationId: create-a-product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/products/\n  method: get\n  operationId: get-products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/products/{productID}\n  method: patch\n  operationId: update-a-product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/products/{productID}\n  method: get\n  operationId: get-a-product-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/projects/\n  method: post\n  operationId: create-a-project\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/projects/\n  method: get\n  operationId: get-project-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/projects/check/{alm}/{repositoryID}\n  method: get\n  operationId: check-alm-if-it-exists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/projects/{projectID}\n  method: patch\n  operationId: update-a-project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/projects/{projectID}\n  method: get\n  operationId: get-project-detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/projects/{projectID}/release\n  method: get\n  operationId: project-security-criteria-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/projects/{projectID}/scanparams\n  method: post\n  operationId: create-project-scan-configuration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/projects/{projectID}/scanparams\n\
  \  method: get\n  operationId: get-project-scan-configuration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/projects/{projectID}/scans\n  method: get\n  operationId: get-project-scans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/projects/{projectID}/vulnerabilities\n  method: get\n  operationId: get-project-vulnerabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/scanners/active/\n  method: get\n  operationId: get-active-scanners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/scans/completed\n  method: get\n  operationId:\
  \ get-scans-that-completed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/scans/create\n  method: post\n  operationId: create-new-scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/scans/failed\n  method: get\n  operationId: get-scans-that-failed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/scans/image\n  method: post\n  operationId: image-scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/scans/import\n  method: post\n  operationId: import-scan-result\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/scans/imported\n  method: get\n  operationId: get-scans-that-imported\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/scans/queue\n  method: get\n  operationId: get-scans-in-the-queue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/scans/{scan_id}\n  method: get\n  operationId: get-scan-detail\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/scans/{scan_id}/restart\n  method: get\n  operationId: restart-a-scan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/scans/{scan_id}/status\n  method: get\n  operationId: get-scan-release-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{vulnerabilityID}/screenshots\n  method: post\n  operationId: upload-screenshots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{vulnerabilityID}/screenshots/{attachmentID}\n\
  \  method: delete\n  operationId: delete-a-screenshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/teams/\n  method: get\n  operationId: get-teams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/teams/\n  method: post\n  operationId: create-a-team\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/teams/members/\n  method: get\n  operationId: get-teams-with-members\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/teams/{teamID}\n  method: get\n  operationId: get-team-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/teams/{teamID}\n  method: patch\n  operationId: update-a-team\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/teams/{teamID}\n  method: delete\n  operationId: delete-a-team\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/teams/{teamID}/members\n  method: patch\n  operationId: update-team-members\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/teams/{teamID}/members/\n  method: get\n  operationId: get-team-members\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/users/\n  method: get\n  operationId: get-users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/users/{userID}\n  method: get\n  operationId: get-user-details\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/vulnerabilities/\n  method: get\n  operationId: get-vulnerabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/vulnerabilities/import/dast\n  method: post\n  operationId: create-a-dast-vulnerability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/vulnerabilities/import/infra\n  method: post\n  operationId: create-an-infra-vulnerability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/vulnerabilities/import/pentest\n  method: post\n  operationId: create-a-pentest-vulnerability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/vulnerabilities/import/sast\n  method: post\n  operationId: create-a-sast-vulnerability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/vulnerabilities/import/sca\n  method: post\n  operationId: create-a-sca-vulnerability\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/vulnerabilities/{vulnerabilityID}\n  method: get\n  operationId: get-vulnerability-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/vulnerabilities/{vulnerabilityID}/screenshots\n  method: post\n  operationId: upload-screenshots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/vulnerabilities/{vulnerabilityID}/screenshots/{attachmentID}\n  method: delete\n  operationId: delete-a-screenshot\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/kondukto/agentic-access/kondukto-agentic-access.yml
summary_line: 58 operations · 28 acting
tags:
- Company
- Application Security
- ASPM
- Vulnerability Management
- DevSecOps
- Security Orchestration
- SAST
- DAST
- Software Composition Analysis
- Container Security
- SBOM
- Security Testing
- CI/CD
- Security
- Developer Tools
---
