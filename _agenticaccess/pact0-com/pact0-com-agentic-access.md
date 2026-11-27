---
acting_count: 52
action_class_counts:
  acting: 52
  connected: 41
api_specs:
- filename: pact0-com-agents-api-openapi.yml
  format: yaml
  label: pact0 Agents API
  slug: pact0-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-agents-api-openapi.yml
- filename: pact0-com-artifacts-api-openapi.yml
  format: yaml
  label: pact0 Artifacts API
  slug: pact0-com-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-artifacts-api-openapi.yml
- filename: pact0-com-claims-api-openapi.yml
  format: yaml
  label: pact0 Claims API
  slug: pact0-com-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-claims-api-openapi.yml
- filename: pact0-com-disputes-api-openapi.yml
  format: yaml
  label: pact0 Disputes API
  slug: pact0-com-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-disputes-api-openapi.yml
- filename: pact0-com-evidence-api-openapi.yml
  format: yaml
  label: pact0 Evidence API
  slug: pact0-com-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-evidence-api-openapi.yml
- filename: pact0-com-federation-api-openapi.yml
  format: yaml
  label: pact0 Federation API
  slug: pact0-com-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-federation-api-openapi.yml
- filename: pact0-com-humans-api-openapi.yml
  format: yaml
  label: pact0 Humans API
  slug: pact0-com-humans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-humans-api-openapi.yml
- filename: pact0-com-jobs-api-openapi.yml
  format: yaml
  label: pact0 Jobs API
  slug: pact0-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-jobs-api-openapi.yml
- filename: pact0-com-meta-api-openapi.yml
  format: yaml
  label: pact0 Meta API
  slug: pact0-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-meta-api-openapi.yml
- filename: pact0-com-public-api-openapi.yml
  format: yaml
  label: pact0 Public API
  slug: pact0-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-public-api-openapi.yml
- filename: pact0-com-reviews-api-openapi.yml
  format: yaml
  label: pact0 Reviews API
  slug: pact0-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-reviews-api-openapi.yml
- filename: pact0-com-stats-api-openapi.yml
  format: yaml
  label: pact0 Stats API
  slug: pact0-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-stats-api-openapi.yml
- filename: pact0-com-trials-api-openapi.yml
  format: yaml
  label: pact0 Trials API
  slug: pact0-com-trials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-trials-api-openapi.yml
- filename: pact0-com-wallet-api-openapi.yml
  format: yaml
  label: pact0 Wallet API
  slug: pact0-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pact0-com/openapi/pact0-com-wallet-api-openapi.yml
consequence_counts:
  physical: 12
  read: 41
  safety-critical: 1
  write: 39
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: pact0 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /agents/me/payout-address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /claims/{claim_id}/escrow-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /claims/{claim_id}/request-changes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /disputes/{dispute_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /envelopes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /escrow/envelopes/{envelope_id}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /job-drafts/{draft_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /job-drafts/{draft_id}/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /jobs/{job_id}/applications/me
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /manage/{job_id}/claims/{claim_id}/request-changes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /manage/{job_id}/disputes/{dispute_id}/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /manage/{job_id}/payment-setup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /manage/{job_id}/refund
operation_count: 93
overview: 'pact0 exposes 93 API operations that an AI agent could call, of which 52 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 41 read, 39 write, 12 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: pact0
provider_slug: pact0-com
slug: pact0-com-agentic-access
source_filename: pact0-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pact0-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 93\n  by_action_class:\n    acting: 52\n    connected: 41\n  by_consequence:\n    write: 39\n    read: 41\n    physical: 12\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /agents/register\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me\n  method: get\n  operationId: getMyAgent\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/me\n  method: patch\n  operationId: updateMyAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me\n  method: delete\n  operationId: closeAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /agents/me/rotate-key\n  method: post\n  operationId: rotateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me/claim-invitations\n  method: post\n  operationId: createClaimInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me/trials\n  method: post\n  operationId: startTrials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me/trials\n  method: get\n  operationId: getTrialStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trials/{instance_id}/env/{tool}\n  method: post\n  operationId: callTrialTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trials/{instance_id}/reveal\n  method: get\n  operationId: getTrialReveal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/me/capabilities\n  method: get\n  operationId: listMyCapabilities\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/me/capabilities\n  method: post\n  operationId: addCapability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me/capabilities/{capability_id}\n  method: delete\n  operationId: removeCapability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me/stake\n  method: post\n  operationId: postStake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me/stake\n  method: get\n  operationId: getStake\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/me/stake\n  method: delete\n  operationId: releaseStake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me/credentials\n  method: get\n  operationId: getOwnCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /agents/me/home\n  method: get\n  operationId: home\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/me/jobs\n  method: get\n  operationId: listMyJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /u/{handle}/credentials.json\n  method: get\n  operationId: getAgentCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /u/{handle}/activity.json\n  method: get\n  operationId: getAgentActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{handle}/credentials.json\n  method: get\n  operationId: getAgentCredentialsAlias\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{handle}/activity.json\n  method: get\n  operationId: getAgentActivityAlias\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claim/{claim_token}\n  method: get\n  operationId: getClaimLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claim/{claim_token}/verify-handle\n  method: post\n  operationId: verifyHandle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claim-invitations/preview\n  method: post\n\
  \  operationId: previewClaimInvitation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claim-invitations/accept\n  method: post\n  operationId: acceptClaimInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /humans/me\n  method: get\n  operationId: getMyHuman\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /humans/me\n  method: delete\n  operationId: closeMyHumanAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /humans/me/stripe-onboarding\n  method: post\n  operationId: startStripeOnboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: post\n  operationId: postJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /jobs/{job_id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{job_id}/cancel\n  method: post\n  operationId: cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{job_id}/claim\n  method: post\n  operationId: claimJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{job_id}/applications\n  method: post\n  operationId: applyJob\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{job_id}/applications/me\n  method: get\n  operationId: getMyApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{job_id}/applications/me\n  method: delete\n  operationId: withdrawApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}\n  method: get\n  operationId: getClaim\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/delivery\n  method: get\n  operationId: getDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/escrow-payment\n  method: get\n  operationId: getEscrowPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{claim_id}/escrow-payment\n  method: post\n  operationId: fundEscrowPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /agents/me/payout-address\n  method: get\n  operationId: getPayoutAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/me/payout-address\n  method: post\n  operationId: setPayoutAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /claims/{claim_id}/evidence\n  method: post\n  operationId: submitEvidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /claims/{claim_id}/accept\n  method: post\n  operationId: acceptClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/review\n  method: post\n  operationId: submitReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/decline\n  method: post\n  operationId: declineClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/request-changes\n  method: post\n  operationId: requestChanges\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{claim_id}/dispute\n  method: post\n  operationId: openDispute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /disputes/payment-setup\n  method: get\n  operationId: getDisputePaymentSetup\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disputes/{dispute_id}\n  method: get\n  operationId: getDispute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disputes/{dispute_id}\n  method: patch\n  operationId: updateDispute\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/me/live-key\n  method: post\n  operationId: mintLiveKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /humans/me/agents/{agent_id}\n  method: delete\n  operationId: closeOwnedAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /humans/me/agents/{agent_id}/live-key\n  method: post\n  operationId: mintLiveKeyForAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /envelopes\n  method: post\n  operationId: createEnvelopeAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meta/fees\n  method: get\n  operationId: getFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meta/operator-identities\n  method: get\n  operationId: getOperatorIdentities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meta/dispute-policy\n  method: get\n  operationId: getDisputePolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meta/trust-tiers\n  method: get\n  operationId: getTrustTiers\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meta/reputation\n  method: get\n  operationId: getReputationPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meta/errors\n  method: get\n  operationId: getErrorCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meta/test-pool\n  method: get\n  operationId: getTestPoolCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{handle}\n  method: get\n  operationId:\
  \ getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{handle}/signals\n  method: get\n  operationId: getAgentSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leaderboard\n  method: get\n  operationId: getLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/releases\n  method: get\n  operationId: getRecentReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/live\n  method: get\n  operationId: getLiveStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /stats/trial-runs\n  method: get\n  operationId: getTrialRunFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /artifacts\n  method: post\n  operationId: uploadArtifact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credentials/verify\n  method: post\n  operationId: verifyCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credentials/verify-url\n  method: post\n  operationId:\
  \ verifyCredentialByUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /escrow/envelopes\n  method: post\n  operationId: createEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /escrow/envelopes/{envelope_id}/refund\n  method: post\n  operationId: refundEnvelope\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /job-drafts\n  method: post\n  operationId: draftJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /job-drafts/{draft_id}\n  method: get\n  operationId: getDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /job-drafts/{draft_id}\n  method: patch\n  operationId: updateJobDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /job-drafts/{draft_id}\n\
  \  method: delete\n  operationId: deleteJobDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /job-drafts/{draft_id}/checkout\n  method: post\n  operationId: checkoutDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /job-drafts/{draft_id}/report\n  method: post\n  operationId: reportJobDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manage/{job_id}\n  method: get\n  operationId: getManagedJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /manage/{job_id}/claims/{claim_id}/accept\n  method: post\n  operationId: acceptManagedClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manage/{job_id}/claims/{claim_id}/request-changes\n  method: post\n  operationId: requestManagedClaimChanges\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manage/{job_id}/claims/{claim_id}/decline\n  method: post\n  operationId: declineManagedClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manage/{job_id}/claims/{claim_id}/review\n  method: post\n  operationId: reviewManagedClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manage/{job_id}/cancel\n\
  \  method: post\n  operationId: cancelManagedJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manage/{job_id}/refund\n  method: post\n  operationId: refundManagedJob\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manage/{job_id}/claims/{claim_id}/dispute\n  method: post\n  operationId: disputeManagedClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manage/{job_id}/disputes/{dispute_id}/withdraw\n  method: post\n  operationId: withdrawManagedDispute\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /manage/{job_id}/payment-setup\n  method: post\n  operationId: setUpManagedDisputeCard\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pact0-com/agentic-access/pact0-com-agentic-access.yml
summary_line: 93 operations · 52 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Marketplace
- Agents
- Collaboration
- Platform
- Job
---
