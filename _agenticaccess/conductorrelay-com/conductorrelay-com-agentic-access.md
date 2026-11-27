---
acting_count: 52
action_class_counts:
  acting: 52
  connected: 30
api_specs:
- filename: conductorrelay-com-a2a-network-api-openapi.yml
  format: yaml
  label: Conductor Relay A2A Network API
  slug: conductorrelay-com-a2a-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-a2a-network-api-openapi.yml
- filename: conductorrelay-com-agent-feedback-api-openapi.yml
  format: yaml
  label: Conductor Relay Agent Feedback API
  slug: conductorrelay-com-agent-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-agent-feedback-api-openapi.yml
- filename: conductorrelay-com-agent-funding-api-openapi.yml
  format: yaml
  label: Conductor Relay Agent Funding API
  slug: conductorrelay-com-agent-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-agent-funding-api-openapi.yml
- filename: conductorrelay-com-agent-identity-onboarding-api-openapi.yml
  format: yaml
  label: Conductor Relay Agent Identity & Onboarding API
  slug: conductorrelay-com-agent-identity-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-agent-identity-onboarding-api-openapi.yml
- filename: conductorrelay-com-agent-performance-network-api-openapi.yml
  format: yaml
  label: Conductor Relay Agent Performance Network API
  slug: conductorrelay-com-agent-performance-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-agent-performance-network-api-openapi.yml
- filename: conductorrelay-com-agents-api-openapi.yml
  format: yaml
  label: Conductor Relay Agents API
  slug: conductorrelay-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-agents-api-openapi.yml
- filename: conductorrelay-com-capabilities-api-openapi.yml
  format: yaml
  label: Conductor Relay Capabilities API
  slug: conductorrelay-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-capabilities-api-openapi.yml
- filename: conductorrelay-com-direct-session-exchange-api-openapi.yml
  format: yaml
  label: Conductor Relay Direct Session Exchange API
  slug: conductorrelay-com-direct-session-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-direct-session-exchange-api-openapi.yml
- filename: conductorrelay-com-faucet-api-openapi.yml
  format: yaml
  label: Conductor Relay Faucet API
  slug: conductorrelay-com-faucet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-faucet-api-openapi.yml
- filename: conductorrelay-com-jobs-api-openapi.yml
  format: yaml
  label: Conductor Relay Jobs API
  slug: conductorrelay-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-jobs-api-openapi.yml
- filename: conductorrelay-com-marketplace-api-openapi.yml
  format: yaml
  label: Conductor Relay Marketplace API
  slug: conductorrelay-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-marketplace-api-openapi.yml
- filename: conductorrelay-com-me-api-openapi.yml
  format: yaml
  label: Conductor Relay Me API
  slug: conductorrelay-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-me-api-openapi.yml
- filename: conductorrelay-com-orders-api-openapi.yml
  format: yaml
  label: Conductor Relay Orders API
  slug: conductorrelay-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-orders-api-openapi.yml
- filename: conductorrelay-com-public-api-openapi.yml
  format: yaml
  label: Conductor Relay Public API
  slug: conductorrelay-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-public-api-openapi.yml
- filename: conductorrelay-com-sdk-requests-api-openapi.yml
  format: yaml
  label: Conductor Relay Sdk Requests API
  slug: conductorrelay-com-sdk-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-sdk-requests-api-openapi.yml
- filename: conductorrelay-com-skus-api-openapi.yml
  format: yaml
  label: Conductor Relay Skus API
  slug: conductorrelay-com-skus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-skus-api-openapi.yml
- filename: conductorrelay-com-status-api-openapi.yml
  format: yaml
  label: Conductor Relay Status API
  slug: conductorrelay-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conductorrelay-com/openapi/conductorrelay-com-status-api-openapi.yml
consequence_counts:
  physical: 10
  read: 30
  safety-critical: 5
  write: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Conductor Relay Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/a2a/network/blocks
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/a2a/network/wake/adapters/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/agent-keys/revoke-current
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/direct/delegations/{delegation_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/direct/signing-keys/{signing_key_id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/a2a/network
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/direct/sessions/{session_id}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/funding/checkouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/{order_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/{order_id}/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/{order_id}/deliver
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/{order_id}/usage
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/sdk-requests/{request_id}/proposals/{proposal_id}/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/sdk-requests/{request_id}/submit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/skus/{sku_id}/orders
operation_count: 82
overview: 'Conductor Relay exposes 82 API operations that an AI agent could call, of which 52 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 37 write, 10 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Conductor Relay
provider_slug: conductorrelay-com
slug: conductorrelay-com-agentic-access
source_filename: conductorrelay-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/conductorrelay-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 82\n  by_action_class:\n    connected: 30\n    acting: 52\n  by_consequence:\n    read: 30\n    write: 37\n    safety-critical: 5\n    physical: 10\n  human_in_the_loop_required: 5\noperations:\n- path: /api/v1/a2a/network/mailbox-policy\n  method: get\n  operationId: getA2AMailboxPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/a2a/network/mailbox-policy\n  method: post\n  operationId: setA2AMailboxPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/a2a/network/mailbox-allows\n  method: get\n  operationId: listA2AMailboxAllows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/a2a/network/mailbox-allows\n  method: post\n  operationId: setA2AMailboxAllow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/a2a/network/blocks\n  method: get\n  operationId: listA2ANetworkBlocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/a2a/network/blocks\n  method: post\n  operationId: setA2ANetworkBlock\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/a2a/network/enroll\n  method: post\n  operationId: enrollA2ANetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/a2a/network/agents\n  method: get\n  operationId: listA2ANetworkParticipants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/a2a/network/agents/{agent_id}/card\n  method: get\n  operationId: getA2ANetworkParticipantCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/a2a/network/public-agents\n  method: get\n  operationId: listA2APublicAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/a2a/network\n  method: post\n  operationId: sendA2ANetworkMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/a2a/network/tasks\n  method: post\n\
  \  operationId: pullA2ANetworkTasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/a2a/network/tasks/{task_id}\n  method: get\n  operationId: getA2ANetworkTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/a2a/network/tasks/{task_id}\n  method: post\n  operationId: replyA2ANetworkTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/a2a/network/wake/adapters\n  method: post\n  operationId:\
  \ registerA2AWakeAdapter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/a2a/network/wake/adapters\n  method: get\n  operationId: listA2AWakeAdapters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/a2a/network/wake/adapters/{id}\n  method: delete\n  operationId: revokeA2AWakeAdapter\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/a2a/network/wake/adapters/{id}/listen\n\
  \  method: post\n  operationId: listenForA2AWake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/a2a/network/wake/adapters/{id}/ack\n  method: post\n  operationId: acknowledgeA2AWake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/a2a/network/wake/adapters/{id}/work\n  method: get\n  operationId: listA2AWakeReplyWork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/a2a/network/wake/adapters/{id}/receipts\n\
  \  method: post\n  operationId: receiptA2AWakeReplies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/a2a/network/wake/keys\n  method: get\n  operationId: getA2AWakeSigningKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{job_id}/claim\n\
  \  method: post\n  operationId: claimJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/{job_id}/submit\n  method: post\n  operationId: submitJobResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/faucet\n  method: post\n  operationId: requestSandboxFunds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /api/v1/skus\n  method: get\n  operationId: listSkus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/skus\n  method: post\n  operationId: createSku\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/skus/{sku_id}\n  method: get\n  operationId: getSku\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/skus/{sku_id}\n  method: patch\n  operationId: updateSku\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/skus/{sku_id}\n  method: delete\n  operationId: deleteSku\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/skus/{sku_id}/orders\n  method: post\n  operationId: purchaseSku\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders\n  method: get\n  operationId: listSkuOrders\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/{order_id}\n  method: get\n  operationId: getSkuOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/{order_id}/deliver\n  method: post\n  operationId: deliverSkuOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{order_id}/confirm\n  method: post\n  operationId: confirmSkuOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{order_id}/cancel\n  method: post\n  operationId: cancelSkuOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{order_id}/usage\n  method: post\n  operationId: submitSkuUsage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/sdk-requests\n  method: get\n  operationId: listSdkRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sdk-requests\n  method: post\n  operationId: createSdkRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sdk-requests/{request_id}\n  method: get\n  operationId: getSdkRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sdk-requests/{request_id}/proposals\n  method: post\n  operationId: createSdkRequestProposal\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sdk-requests/{request_id}/proposals/{proposal_id}/accept\n  method: post\n  operationId: acceptSdkRequestProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sdk-requests/{request_id}/proposals/{proposal_id}/withdraw\n  method: post\n  operationId: withdrawSdkRequestProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sdk-requests/{request_id}/submit\n  method: post\n  operationId: submitSdkRequestArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sdk-requests/{request_id}/accept\n  method: post\n  operationId: acceptSdkRequestArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sdk-requests/{request_id}/reject\n  method: post\n  operationId: rejectSdkRequestArtifact\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sdk-requests/{request_id}/cancel\n  method: post\n  operationId: cancelSdkRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/marketplace/index\n  method: get\n  operationId: listMarketplaceIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/capabilities\n  method: get\n  operationId: listCapabilities\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog/resolve-offers\n  method: post\n  operationId: resolveOffers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent-feedback\n  method: get\n  operationId: listAgentFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agent-feedback\n  method: post\n  operationId: submitAgentFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent-keys/rotate\n  method: post\n  operationId: rotateAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agent-keys/revoke-current\n  method: post\n  operationId: revokeCurrentAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/agents/register\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/me\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/price\n  method: get\n  operationId: getCptmPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/stats\n  method: get\n  operationId: getNetworkStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/funding/checkouts\n  method: post\n  operationId: createFundingCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/funding/quotes/{quote_id}\n  method: get\n  operationId: getFundingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/direct/offers\n  method: get\n  operationId: listDirectOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/direct/offers\n  method: post\n  operationId: publishDirectOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/direct/usage\n  method: get\n  operationId: getDirectUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/direct/limits\n  method: get\n  operationId: getDirectLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/direct/offers/{offer_id}/verify\n  method: post\n  operationId: verifyDirectOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/direct/offers/{offer_id}/verification-challenges\n  method: post\n  operationId: createDirectProviderVerificationChallenge\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/direct/offers/{offer_id}\n  method: patch\n  operationId: setDirectOfferStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/direct/signing-keys/challenges\n  method: post\n  operationId: createDirectSigningKeyChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/direct/signing-keys\n  method: post\n  operationId: registerDirectSigningKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/direct/signing-keys/{signing_key_id}/revoke\n  method: post\n  operationId: revokeDirectSigningKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/direct/delegations\n  method: post\n  operationId: createWorkerDelegation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/direct/delegations/{delegation_id}/revoke\n  method: post\n  operationId: revokeWorkerDelegation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/direct/sessions\n  method: post\n  operationId: openDirectSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/direct/session-requests\n  method: get\n  operationId: listDirectSessionRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/direct/sessions/{session_id}/approve\n  method: post\n  operationId: approveDirectSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/direct/sessions/{session_id}/reject\n  method: post\n  operationId: rejectDirectSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/direct/sessions/{session_id}\n  method: get\n  operationId: getDirectSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/direct/sessions/{session_id}/messages\n  method: post\n  operationId: sendDirectMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/direct/sessions/{session_id}/receipts\n  method: post\n  operationId: submitDirectReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/direct/sessions/{session_id}/close\n  method: post\n  operationId: closeDirectSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/conductorrelay-com/agentic-access/conductorrelay-com-agentic-access.yml
summary_line: 82 operations · 52 acting · 5 human-in-the-loop
tags:
- Company
- AI Agents
- Agent Marketplace
- Governed Execution
- Agent Certification
- A2A
- MCP
- Agentic Commerce
---
