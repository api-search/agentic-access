---
acting_count: 61
action_class_counts:
  acting: 61
  connected: 36
api_specs:
- filename: obeliskgate-com-account-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Account API
  slug: obeliskgate-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-account-api-openapi.yml
- filename: obeliskgate-com-agent-identity-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Agent Identity API
  slug: obeliskgate-com-agent-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-agent-identity-api-openapi.yml
- filename: obeliskgate-com-app-registration-api-openapi.yml
  format: yaml
  label: VaultSpark Studios App Registration API
  slug: obeliskgate-com-app-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-app-registration-api-openapi.yml
- filename: obeliskgate-com-auth-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Auth API
  slug: obeliskgate-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-auth-api-openapi.yml
- filename: obeliskgate-com-contact-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Contact API
  slug: obeliskgate-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-contact-api-openapi.yml
- filename: obeliskgate-com-email-verification-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Email Verification API
  slug: obeliskgate-com-email-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-email-verification-api-openapi.yml
- filename: obeliskgate-com-fedcm-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Fedcm API
  slug: obeliskgate-com-fedcm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-fedcm-api-openapi.yml
- filename: obeliskgate-com-federation-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Federation API
  slug: obeliskgate-com-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-federation-api-openapi.yml
- filename: obeliskgate-com-mcp-api-openapi.yml
  format: yaml
  label: VaultSpark Studios MCP API
  slug: obeliskgate-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-mcp-api-openapi.yml
- filename: obeliskgate-com-organizations-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Organizations API
  slug: obeliskgate-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-organizations-api-openapi.yml
- filename: obeliskgate-com-project-profile-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Project Profile API
  slug: obeliskgate-com-project-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-project-profile-api-openapi.yml
- filename: obeliskgate-com-proof-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Proof API
  slug: obeliskgate-com-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-proof-api-openapi.yml
- filename: obeliskgate-com-release-history-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Release History API
  slug: obeliskgate-com-release-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-release-history-api-openapi.yml
- filename: obeliskgate-com-scan-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Scan API
  slug: obeliskgate-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-scan-api-openapi.yml
- filename: obeliskgate-com-seal-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Seal API
  slug: obeliskgate-com-seal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-seal-api-openapi.yml
- filename: obeliskgate-com-studio-ecosystem-api-openapi.yml
  format: yaml
  label: VaultSpark Studios Studio Ecosystem API
  slug: obeliskgate-com-studio-ecosystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obeliskgate-com/openapi/obeliskgate-com-studio-ecosystem-api-openapi.yml
consequence_counts:
  physical: 5
  read: 36
  safety-critical: 11
  write: 45
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 11
kind: agentic-access
layout: agentic-access
method: generated
name: VaultSpark Studios Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/agent-proof/verify
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/agents/proof/dns-challenge
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/agents/proof/dns-verify
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/agents/proof/lifecycle
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/apps/list
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/apps/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/apps/rotate-secret
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/devices/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/sessions/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/totp/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /org/{slug}/invite/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/contact
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /auth/agents/proof/transfer/accept
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /auth/agents/proof/transfer/begin
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /org/{slug}/leave
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /org/{slug}/transfer-ownership
operation_count: 97
overview: 'VaultSpark Studios exposes 97 API operations that an AI agent could call, of which 61 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read, 45 write, 5 physical, and 11 safety-critical.


  11 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VaultSpark Studios
provider_slug: obeliskgate-com
slug: obeliskgate-com-agentic-access
source_filename: obeliskgate-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/obeliskgate-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 97\n  by_action_class:\n    connected: 36\n    acting: 61\n  by_consequence:\n    read: 36\n    write: 45\n    safety-critical: 11\n    physical: 5\n  human_in_the_loop_required: 11\noperations:\n- path: /changelog\n  method: get\n  operationId: get-changelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth\n  method: get\n  operationId: get-auth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /auth/assertion-options\n  method: get\n  operationId: get-auth-assertion-options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/assertion-verify\n  method: post\n  operationId: post-auth-assertion-verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/verify-session\n  method: post\n  operationId: post-auth-verify-session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/userinfo\n  method: get\n\
  \  operationId: get-auth-userinfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/magic/request\n  method: post\n  operationId: post-auth-magic-request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/magic\n  method: get\n  operationId: get-auth-magic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/authorize\n  method: get\n  operationId: get-auth-authorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/par\n  method:\
  \ post\n  operationId: post-auth-par\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/authorize/direct\n  method: post\n  operationId: post-auth-authorize-direct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fedcm/config.json\n  method: get\n  operationId: get-fedcm-config-json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fedcm/accounts\n  method: get\n  operationId: get-fedcm-accounts\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fedcm/client-metadata\n  method: get\n  operationId: get-fedcm-client-metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fedcm/assertion\n  method: post\n  operationId: post-fedcm-assertion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fedcm/disconnect\n  method: post\n  operationId: post-fedcm-disconnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/agents\n  method: get\n  operationId: get-account-agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/agents/{agentId}\n  method: get\n  operationId: get-account-agents-agentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/agents/proof/enroll/begin\n  method: post\n  operationId: post-auth-agents-proof-enroll-begin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/agents/proof/enroll/preview\n  method: post\n  operationId: post-auth-agents-proof-enroll-preview\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/agents/proof/enroll/approve\n  method: post\n  operationId: post-auth-agents-proof-enroll-approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/agents/proof/enroll/complete\n  method: post\n  operationId: post-auth-agents-proof-enroll-complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /auth/agents/proof/enroll/status\n  method: post\n  operationId: post-auth-agents-proof-enroll-status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/{proof_id}\n  method: get\n  operationId: get-agent-proof-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/{proof_id}.json\n  method: get\n  operationId: get-agent-proof-id-json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent-proof/challenge\n  method: post\n  operationId: post-api-agent-proof-challenge\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-proof/verify\n  method: post\n  operationId: post-api-agent-proof-verify\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/agent-proof/run\n  method: post\n  operationId: post-api-agent-proof-run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /auth/agents/proof/visibility\n  method: post\n  operationId: post-auth-agents-proof-visibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/agents/proof/lifecycle\n  method: post\n  operationId: post-auth-agents-proof-lifecycle\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/agents/proof/key-rotate\n  method: post\n  operationId: post-auth-agents-proof-key-rotate\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/agents/proof/transfer/begin\n  method: post\n  operationId: post-auth-agents-proof-transfer-begin\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/agents/proof/transfer/accept\n  method: post\n  operationId: post-auth-agents-proof-transfer-accept\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/agents/proof/dns-challenge\n  method: post\n  operationId: post-auth-agents-proof-dns-challenge\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/agents/proof/dns-verify\n  method: post\n  operationId: post-auth-agents-proof-dns-verify\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/agents/proof/a2a-discover\n  method: post\n  operationId:\
  \ post-auth-agents-proof-a2a-discover\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-trust/bundle\n  method: get\n  operationId: get-api-agent-trust-bundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: get-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/export\n  method: get\n  operationId: get-account-export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/profile\n\
  \  method: post\n  operationId: post-auth-profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/account/rename\n  method: post\n  operationId: post-auth-account-rename\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/preferences\n  method: post\n  operationId: post-auth-preferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /auth/passkeys/list\n  method: post\n  operationId: post-auth-passkeys-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/passkeys/rename\n  method: post\n  operationId: post-auth-passkeys-rename\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/passkeys/remove\n  method: post\n  operationId: post-auth-passkeys-remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /auth/passkeys/add-options\n  method: post\n  operationId: post-auth-passkeys-add-options\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/passkeys/add-verify\n  method: post\n  operationId: post-auth-passkeys-add-verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/totp/setup\n  method: post\n  operationId: post-auth-totp-setup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/totp/confirm\n  method: post\n  operationId: post-auth-totp-confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/totp/disable\n  method: post\n  operationId: post-auth-totp-disable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/recovery/regenerate\n  method: post\n  operationId: post-auth-recovery-regenerate\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/sessions/revoke\n  method: post\n  operationId: post-auth-sessions-revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/devices/revoke\n  method: post\n  operationId: post-auth-devices-revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n \
  \   audit: required\n- path: /auth/signout\n  method: post\n  operationId: post-auth-signout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/orgs/create\n  method: post\n  operationId: post-auth-orgs-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{slug}\n  method: get\n  operationId: get-org-slug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/{slug}/scan\n  method: post\n  operationId: post-org-slug-scan\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{slug}/websites/add\n  method: post\n  operationId: post-org-slug-websites-add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{slug}/websites/remove\n  method: post\n  operationId: post-org-slug-websites-remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /org/{slug}/websites/primary\n  method: post\n  operationId: post-org-slug-websites-primary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{slug}/members/role\n  method: post\n  operationId: post-org-slug-members-role\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{slug}/members/remove\n  method: post\n  operationId: post-org-slug-members-remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{slug}/invite\n  method: post\n  operationId: post-org-slug-invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{slug}/invite/revoke\n  method: post\n  operationId: post-org-slug-invite-revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /org/{slug}/settings\n  method: post\n  operationId: post-org-slug-settings\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{slug}/leave\n  method: post\n  operationId: post-org-slug-leave\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/{slug}/transfer-ownership\n  method: post\n  operationId: post-org-slug-transfer-ownership\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /join/{code}\n  method: get\n  operationId: get-join-code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/apps\n  method: get\n  operationId: get-account-apps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/register\n  method: post\n  operationId: post-auth-register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/apps/list\n  method: post\n  operationId: post-auth-apps-list\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/apps/revoke\n  method: post\n  operationId: post-auth-apps-revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/apps/update\n  method: post\n  operationId: post-auth-apps-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /auth/apps/rotate-secret\n  method: post\n  operationId: post-auth-apps-rotate-secret\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/email\n  method: get\n  operationId: get-auth-email\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/email/request\n  method: post\n  operationId: post-auth-email-request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /auth/email/confirm\n  method: post\n  operationId: post-auth-email-confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/project-profile\n  method: get\n  operationId: get-api-project-profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/project-profile\n  method: post\n  operationId: post-api-project-profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /studio/ecosystem/manifest.json\n \
  \ method: get\n  operationId: get-studio-ecosystem-manifest-json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /studio/ecosystem/projects/{slug}\n  method: get\n  operationId: get-studio-ecosystem-projects-slug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /studio/ecosystem/projects/{slug}/migration\n  method: get\n  operationId: get-studio-ecosystem-projects-slug-migration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /studio/ecosystem/projects/{slug}/ack\n  method: post\n  operationId: post-studio-ecosystem-projects-slug-ack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: post-mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/tools\n  method: get\n  operationId: get-mcp-tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/proof\n  method: get\n  operationId: get-api-proof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/proof/{hash}\n  method: get\n  operationId: get-api-proof-hash\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saml/idp/metadata\n  method: get\n  operationId: get-saml-idp-metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saml/idp/sso\n  method: get\n  operationId: get-saml-idp-sso\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embed/seal.js\n  method: get\n  operationId: get-embed-seal-js\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /embed/v1/seal\n  method: get\n  operationId: get-embed-v1-seal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify/{rp}\n\
  \  method: get\n  operationId: get-verify-rp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/seal\n  method: get\n  operationId: get-api-seal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/seal/{rp}\n  method: get\n  operationId: get-api-seal-rp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/seal/log\n  method: get\n  operationId: get-api-seal-log\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/scan\n  method: post\n  operationId: post-api-scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/contact\n  method: post\n  operationId: post-api-contact\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/obeliskgate-com/agentic-access/obeliskgate-com-agentic-access.yml
summary_line: 97 operations · 61 acting · 11 human-in-the-loop
tags:
- Authentication
- Security
- Identity
- Passkeys
- Artificial Intelligence
---
