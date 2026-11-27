---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 21
api_specs:
- filename: cognition-labs-attachments-api-openapi.yml
  format: yaml
  label: Cognition Labs Attachments API
  slug: cognition-labs-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-attachments-api-openapi.yml
- filename: cognition-labs-consumption-api-openapi.yml
  format: yaml
  label: Cognition Labs Consumption API
  slug: cognition-labs-consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-consumption-api-openapi.yml
- filename: cognition-labs-enterprise-v3-api-openapi.yml
  format: yaml
  label: Cognition Labs Enterprise (v3) API
  slug: cognition-labs-enterprise-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-enterprise-v3-api-openapi.yml
- filename: cognition-labs-knowledge-api-openapi.yml
  format: yaml
  label: Cognition Labs Knowledge API
  slug: cognition-labs-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-knowledge-api-openapi.yml
- filename: cognition-labs-messages-api-openapi.yml
  format: yaml
  label: Cognition Labs Messages API
  slug: cognition-labs-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-messages-api-openapi.yml
- filename: cognition-labs-organizations-v3-api-openapi.yml
  format: yaml
  label: Cognition Labs Organizations (v3) API
  slug: cognition-labs-organizations-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-organizations-v3-api-openapi.yml
- filename: cognition-labs-playbooks-api-openapi.yml
  format: yaml
  label: Cognition Labs Playbooks API
  slug: cognition-labs-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-playbooks-api-openapi.yml
- filename: cognition-labs-secrets-api-openapi.yml
  format: yaml
  label: Cognition Labs Secrets API
  slug: cognition-labs-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-secrets-api-openapi.yml
- filename: cognition-labs-sessions-api-openapi.yml
  format: yaml
  label: Cognition Labs Sessions API
  slug: cognition-labs-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-sessions-api-openapi.yml
- filename: cognition-labs-enterprise-api-openapi.yml
  format: yaml
  label: Cognition Labs Enterprise API
  slug: cognition-labs-enterprise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-enterprise-api-openapi.yml
- filename: cognition-labs-audit-logs-api-openapi.yml
  format: yaml
  label: Cognition Labs Audit Logs API
  slug: cognition-labs-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognition-labs/openapi/cognition-labs-audit-logs-api-openapi.yml
consequence_counts:
  physical: 2
  read: 21
  safety-critical: 2
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Cognition Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /sessions/{session_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/sessions/{session_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sessions/{session_id}/message
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sessions/{session_id}/message
operation_count: 48
overview: 'Cognition Labs exposes 48 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 23 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cognition Labs
provider_slug: cognition-labs
slug: cognition-labs-agentic-access
source_filename: cognition-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/cognition-labs-attachments-api-openapi.yml, openapi/cognition-labs-audit-logs-api-openapi.yml,\n  openapi/cognition-labs-consumption-api-openapi.yml, openapi/cognition-labs-enterprise-api-openapi.yml,\n  openapi/cognition-labs-enterprise-v3-api-openapi.yml, openapi/cognition-labs-knowledge-api-openapi.yml,\n  openapi/cognition-labs-messages-api-openapi.yml, openapi/cognition-labs-organizations-v3-api-openapi.yml,\n  openapi/cognition-labs-playbooks-api-openapi.yml, openapi/cognition-labs-secrets-api-openapi.yml,\n  openapi/cognition-labs-sessions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    acting: 27\n    connected: 21\n  by_consequence:\n\
  \    write: 23\n    read: 21\n    physical: 2\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /attachments\n  method: post\n  operationId: uploadAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attachments/{attachment_id}\n  method: get\n  operationId: downloadAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attachments\n  method: post\n  operationId: postV1Attachments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/attachments/{uuid}/{name}\n  method: get\n  operationId: getV1AttachmentsByUuidByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audit-logs\n  method: get\n  operationId: getV1AuditLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enterprise/consumption/daily\n  method: get\n  operationId: getEnterpriseDailyConsumption\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{org_id}/consumption/sessions\n  method: get\n  operationId: getSessionDailyConsumption\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /enterprise/consumption\n  method: get\n  operationId: getEnterpriseConsumption\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enterprise/organizations\n  method: get\n  operationId: listEnterpriseOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enterprise/audit-logs\n  method: get\n  operationId: listEnterpriseAuditLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge\n  method: get\n  operationId: listKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge\n  method: post\n  operationId: createKnowledge\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/{knowledge_id}\n  method: put\n  operationId: updateKnowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/{knowledge_id}\n  method: delete\n  operationId: deleteKnowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/knowledge\n  method: get\n  operationId: getV1Knowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/knowledge\n  method: post\n  operationId: postV1Knowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/knowledge/{note_id}\n  method: delete\n  operationId: deleteV1KnowledgeByNoteId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/knowledge/{note_id}\n  method: put\n  operationId: putV1KnowledgeByNoteId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions/{session_id}/message\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{org_id}/sessions\n  method: post\n  operationId: createOrganizationSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/members/users\n  method: get\n  operationId: listOrganizationUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playbooks\n  method: get\n  operationId: listPlaybooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playbooks\n  method: post\n  operationId: createPlaybook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playbooks/{playbook_id}\n  method: get\n  operationId: getPlaybook\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /playbooks/{playbook_id}\n  method: put\n  operationId: updatePlaybook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playbooks/{playbook_id}\n  method: delete\n  operationId: deletePlaybook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/playbooks\n  method: get\n  operationId: getV1Playbooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v1/playbooks\n  method: post\n  operationId: postV1Playbooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/playbooks/{playbook_id}\n  method: get\n  operationId: getV1PlaybooksByPlaybookId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/playbooks/{playbook_id}\n  method: put\n  operationId: putV1PlaybooksByPlaybookId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/playbooks/{playbook_id}\n\
  \  method: delete\n  operationId: deleteV1PlaybooksByPlaybookId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /secrets\n  method: get\n  operationId: listSecrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /secrets\n  method: post\n  operationId: createSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /secrets/{secret_id}\n  method: delete\n  operationId: deleteSecret\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secrets\n  method: get\n  operationId: getV1Secrets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/secrets\n  method: post\n  operationId: postV1Secrets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/secrets/{secret_id}\n  method: delete\n  operationId: deleteV1SecretsBySecretId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions\n  method: post\n  operationId: createSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{session_id}\n  method: get\n  operationId: getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{session_id}\n  method: delete\n  operationId:\
  \ terminateSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /sessions/{session_id}/tags\n  method: put\n  operationId: updateSessionTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions\n  method: get\n  operationId: getV1Sessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions\n  method: post\n  operationId: postV1Sessions\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{session_id}\n  method: get\n  operationId: getV1SessionsBySessionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{session_id}\n  method: delete\n  operationId: deleteV1SessionsBySessionId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/sessions/{session_id}/message\n  method: post\n  operationId: postV1SessionsBySessionIdMessage\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{session_id}/tags\n  method: put\n  operationId: putV1SessionsBySessionIdTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cognition-labs/agentic-access/cognition-labs-agentic-access.yml
summary_line: 48 operations · 27 acting · 2 human-in-the-loop
tags:
- Artificial Intelligence
- AI Agents
- Autonomous Coding
- Software Engineering
- LLM
- Devin
---
