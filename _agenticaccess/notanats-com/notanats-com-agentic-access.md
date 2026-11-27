---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 22
api_specs:
- filename: notanats-com-agent-api-candidates-api-openapi.yml
  format: yaml
  label: notanATS Agent API — candidates API
  slug: notanats-com-agent-api-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notanats-com/openapi/notanats-com-agent-api-candidates-api-openapi.yml
- filename: notanats-com-agent-api-directory-api-openapi.yml
  format: yaml
  label: notanATS Agent API — directory API
  slug: notanats-com-agent-api-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notanats-com/openapi/notanats-com-agent-api-directory-api-openapi.yml
- filename: notanats-com-agent-api-positions-api-openapi.yml
  format: yaml
  label: notanATS Agent API — positions API
  slug: notanats-com-agent-api-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notanats-com/openapi/notanats-com-agent-api-positions-api-openapi.yml
- filename: notanats-com-agent-api-proposals-api-openapi.yml
  format: yaml
  label: notanATS Agent API — proposals API
  slug: notanats-com-agent-api-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notanats-com/openapi/notanats-com-agent-api-proposals-api-openapi.yml
- filename: notanats-com-credential-management-manager-session-api-openapi.yml
  format: yaml
  label: notanATS Credential management — manager session API
  slug: notanats-com-credential-management-manager-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notanats-com/openapi/notanats-com-credential-management-manager-session-api-openapi.yml
- filename: notanats-com-legacy-api-v1-data-reads-api-openapi.yml
  format: yaml
  label: notanATS Legacy /api/v1 — data reads API
  slug: notanats-com-legacy-api-v1-data-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notanats-com/openapi/notanats-com-legacy-api-v1-data-reads-api-openapi.yml
- filename: notanats-com-oauth-admin-review-api-openapi.yml
  format: yaml
  label: notanATS OAuth — admin review API
  slug: notanats-com-oauth-admin-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notanats-com/openapi/notanats-com-oauth-admin-review-api-openapi.yml
- filename: notanats-com-oauth-discovery-api-openapi.yml
  format: yaml
  label: notanATS OAuth — discovery API
  slug: notanats-com-oauth-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notanats-com/openapi/notanats-com-oauth-discovery-api-openapi.yml
- filename: notanats-com-oauth-flow-api-openapi.yml
  format: yaml
  label: notanATS OAuth — flow API
  slug: notanats-com-oauth-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notanats-com/openapi/notanats-com-oauth-flow-api-openapi.yml
consequence_counts:
  read: 22
  safety-critical: 2
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: notanATS Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/agent-credentials/revoke-all
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/agent-credentials/{id}
operation_count: 35
overview: 'notanATS exposes 35 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 11 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: notanATS
provider_slug: notanats-com
slug: notanats-com-agentic-access
source_filename: notanats-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/notanats-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 22\n    acting: 13\n  by_consequence:\n    read: 22\n    write: 11\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/agent/departments\n  method: get\n  operationId: listDepartments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/managers\n  method: get\n  operationId: listManagers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/agent/positions\n  method: get\n  operationId: listPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/positions\n  method: post\n  operationId: createPosition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/positions/{id}\n  method: get\n  operationId: getPosition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/positions/{id}/activate\n  method: post\n  operationId: activatePosition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/positions/{id}/advancement-mode\n  method: patch\n  operationId: setAdvancementMode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/positions/{id}/calibration\n  method: get\n  operationId: getCalibrationProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/positions/{id}/candidates\n  method: get\n  operationId: listCandidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/candidates/{applicationId}\n  method: get\n  operationId: getCandidate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/candidates/{applicationId}/actions\n  method: post\n  operationId: candidateAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent/candidates/{applicationId}/proposals\n  method: get\n  operationId: listCandidateProposals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent/proposals/{id}\n  method: get\n  operationId:\
  \ getProposal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/positions\n  method: get\n  operationId: listLegacyPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/candidates\n  method: get\n  operationId: listLegacyCandidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/applications\n  method: get\n  operationId: listLegacyApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: protectedResourceMetadataMcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: authorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/muse-challenge/{token}\n  method: get\n  operationId: museConnectorChallenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: get\n  operationId: oauthAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: oauthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/userinfo\n  method: get\n  operationId: oauthUserinfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/userinfo\n  method: post\n  operationId: oauthUserinfoPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent-credentials\n  method:\
  \ post\n  operationId: createAgentCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent-credentials\n  method: get\n  operationId: listAgentCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-credentials/{id}\n  method: delete\n  operationId: revokeAgentCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/agent-credentials/revoke-all\n\
  \  method: post\n  operationId: revokeAllAgentCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/agent-credentials/activity\n  method: get\n  operationId: agentCredentialActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/oauth/decision\n  method: post\n  operationId: oauthDecision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/oauth-connection-requests\n\
  \  method: get\n  operationId: listOAuthConnectionRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/oauth-connection-requests/{id}/review\n  method: post\n  operationId: reviewOAuthConnectionRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/oauth-approved-domains\n  method: get\n  operationId: listOAuthApprovedDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/oauth-approved-domains\n  method: post\n  operationId: addOAuthApprovedDomain\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/oauth-approved-domains/{id}\n  method: delete\n  operationId: removeOAuthApprovedDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/notanats-com/agentic-access/notanats-com-agentic-access.yml
summary_line: 35 operations · 13 acting · 2 human-in-the-loop
tags:
- Screening
- Hiring
- Hiring Managers
- Agents
- AI Screening
---
