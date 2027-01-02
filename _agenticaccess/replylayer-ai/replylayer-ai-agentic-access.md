---
acting_count: 64
action_class_counts:
  acting: 64
  connected: 34
api_specs:
- filename: replylayer-ai-account-api-openapi.yml
  format: yaml
  label: ReplyLayer Account API
  slug: replylayer-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-account-api-openapi.yml
- filename: replylayer-ai-attachments-api-openapi.yml
  format: yaml
  label: ReplyLayer Attachments API
  slug: replylayer-ai-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-attachments-api-openapi.yml
- filename: replylayer-ai-domains-api-openapi.yml
  format: yaml
  label: ReplyLayer Domains API
  slug: replylayer-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-domains-api-openapi.yml
- filename: replylayer-ai-drafts-api-openapi.yml
  format: yaml
  label: ReplyLayer Drafts API
  slug: replylayer-ai-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-drafts-api-openapi.yml
- filename: replylayer-ai-inbound-firewall-api-openapi.yml
  format: yaml
  label: ReplyLayer Inbound Firewall API
  slug: replylayer-ai-inbound-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-inbound-firewall-api-openapi.yml
- filename: replylayer-ai-legal-holds-api-openapi.yml
  format: yaml
  label: ReplyLayer Legal Holds API
  slug: replylayer-ai-legal-holds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-legal-holds-api-openapi.yml
- filename: replylayer-ai-mailboxes-api-openapi.yml
  format: yaml
  label: ReplyLayer Mailboxes API
  slug: replylayer-ai-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-mailboxes-api-openapi.yml
- filename: replylayer-ai-messages-api-openapi.yml
  format: yaml
  label: ReplyLayer Messages API
  slug: replylayer-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-messages-api-openapi.yml
- filename: replylayer-ai-policy-api-openapi.yml
  format: yaml
  label: ReplyLayer Policy API
  slug: replylayer-ai-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-policy-api-openapi.yml
- filename: replylayer-ai-recipient-allowlist-api-openapi.yml
  format: yaml
  label: ReplyLayer Recipient Allowlist API
  slug: replylayer-ai-recipient-allowlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-recipient-allowlist-api-openapi.yml
- filename: replylayer-ai-recipients-api-openapi.yml
  format: yaml
  label: ReplyLayer Recipients API
  slug: replylayer-ai-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-recipients-api-openapi.yml
- filename: replylayer-ai-simulator-api-openapi.yml
  format: yaml
  label: ReplyLayer Simulator API
  slug: replylayer-ai-simulator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-simulator-api-openapi.yml
- filename: replylayer-ai-suppressions-api-openapi.yml
  format: yaml
  label: ReplyLayer Suppressions API
  slug: replylayer-ai-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-suppressions-api-openapi.yml
- filename: replylayer-ai-threads-api-openapi.yml
  format: yaml
  label: ReplyLayer Threads API
  slug: replylayer-ai-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-threads-api-openapi.yml
- filename: replylayer-ai-webhooks-api-openapi.yml
  format: yaml
  label: ReplyLayer Webhooks API
  slug: replylayer-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replylayer-ai/openapi/replylayer-ai-webhooks-api-openapi.yml
consequence_counts:
  physical: 5
  read: 34
  safety-critical: 1
  write: 58
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ReplyLayer Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/accounts/api-keys/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/drafts/{id}/release-and-send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/drafts/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/mailboxes/{id}/policy/preview
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/messages/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/{id}/test
operation_count: 98
overview: 'ReplyLayer exposes 98 API operations that an AI agent could call, of which 64 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read, 58 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ReplyLayer
provider_slug: replylayer-ai
slug: replylayer-ai-agentic-access
source_filename: replylayer-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/replylayer-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 98\n  by_action_class:\n    connected: 34\n    acting: 64\n  by_consequence:\n    read: 34\n    write: 58\n    safety-critical: 1\n    physical: 5\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/account/policy\n  method: get\n  operationId: getV1AccountPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/policy\n  method: patch\n  operationId: patchV1AccountPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts\n  method: delete\n  operationId: deleteV1Accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts\n  method: get\n  operationId: getV1Accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/agent-delete-policy\n  method: post\n  operationId: postV1AccountsAgentDeletePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/api-keys\n  method: get\n  operationId: getV1AccountsApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/api-keys\n  method: post\n  operationId: postV1AccountsApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/api-keys/rotate\n  method: post\n  operationId: postV1AccountsApiKeysRotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/api-keys/{id}\n  method: delete\n  operationId: deleteV1AccountsApiKeysById\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/accounts/api-keys/{id}\n  method: patch\n  operationId: patchV1AccountsApiKeysById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/export\n  method: get\n  operationId: getV1AccountsExport\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/quota\n  method: get\n  operationId: getV1AccountsQuota\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/signup\n  method: post\n  operationId: postV1AccountsSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/url-reputation\n  method: post\n  operationId: postV1AccountsUrlReputation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/accounts/usage\n  method: get\n  operationId: getV1AccountsUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{id}\n  method: delete\n  operationId: deleteV1AccountsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attachments\n  method: post\n  operationId: postV1Attachments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attachments/{id}\n\
  \  method: delete\n  operationId: deleteV1AttachmentsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attachments/{id}\n  method: get\n  operationId: getV1AttachmentsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/domains\n  method: post\n  operationId: postV1Domains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{id}/self-hosted-config\n  method: patch\n  operationId: patchV1DomainsByIdSelfHostedConfig\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/domains/{id}/self-hosted-recheck\n  method: post\n  operationId: postV1DomainsByIdSelfHostedRecheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/drafts\n  method: post\n  operationId: postV1Drafts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/drafts/{id}\n  method: delete\n  operationId: deleteV1DraftsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/drafts/{id}\n  method: get\n  operationId: getV1DraftsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/drafts/{id}\n  method: patch\n  operationId: patchV1DraftsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/drafts/{id}/release-and-send\n  method: post\n  operationId:\
  \ postV1DraftsByIdReleaseAndSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/drafts/{id}/send\n  method: post\n  operationId: postV1DraftsByIdSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inbound-blocklist\n  method: get\n  operationId: getV1InboundBlocklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/inbound-blocklist\n  method: post\n  operationId: postV1InboundBlocklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inbound-blocklist/bulk\n  method: post\n  operationId: postV1InboundBlocklistBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inbound-blocklist/{email}\n  method: delete\n  operationId: deleteV1InboundBlocklistByEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/legal-holds\n  method: get\n  operationId: getV1LegalHolds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/legal-holds\n  method: post\n  operationId: postV1LegalHolds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/legal-holds/{id}\n  method: get\n  operationId: getV1LegalHoldsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/legal-holds/{id}/release\n  method: post\n  operationId: postV1LegalHoldsByIdRelease\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes\n  method: get\n  operationId: getV1Mailboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes\n  method: post\n  operationId: postV1Mailboxes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{id}\n  method: delete\n  operationId: deleteV1MailboxesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{id}\n  method: get\n  operationId: getV1MailboxesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{id}\n  method: patch\n  operationId: patchV1MailboxesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{id}/attachment-access\n  method: post\n  operationId: postV1MailboxesByIdAttachmentAccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{id}/drafts\n  method: get\n  operationId: getV1MailboxesByIdDrafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{id}/messages\n  method: get\n  operationId: getV1MailboxesByIdMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{id}/messages/wait\n  method: get\n  operationId: getV1MailboxesByIdMessagesWait\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{id}/outbound-attachments\n  method: post\n  operationId: postV1MailboxesByIdOutboundAttachments\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{id}/policy\n  method: get\n  operationId: getV1MailboxesByIdPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{id}/policy/preview\n  method: post\n  operationId: postV1MailboxesByIdPolicyPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{id}/policy/revisions\n\
  \  method: get\n  operationId: getV1MailboxesByIdPolicyRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{id}/threads\n  method: get\n  operationId: getV1MailboxesByIdThreads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{id}/threads/{thread_id}/read\n  method: post\n  operationId: postV1MailboxesByIdThreadsByThreadIdRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{id}/threads/{thread_id}/star\n  method: patch\n  operationId: patchV1MailboxesByIdThreadsByThreadIdStar\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailboxId}/allowlist\n  method: get\n  operationId: getV1MailboxesByMailboxIdAllowlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailboxId}/allowlist\n  method: post\n  operationId: postV1MailboxesByMailboxIdAllowlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailboxId}/allowlist/blocked-attempts\n  method: get\n  operationId: getV1MailboxesByMailboxIdAllowlistBlockedAttempts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailboxId}/allowlist/bulk\n  method: post\n  operationId: postV1MailboxesByMailboxIdAllowlistBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailboxId}/allowlist/{email}\n  method: delete\n  operationId: deleteV1MailboxesByMailboxIdAllowlistByEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailboxId}/inbound-allowlist\n\
  \  method: get\n  operationId: getV1MailboxesByMailboxIdInboundAllowlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailboxId}/inbound-allowlist\n  method: post\n  operationId: postV1MailboxesByMailboxIdInboundAllowlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailboxId}/inbound-allowlist/blocked-attempts\n  method: get\n  operationId: getV1MailboxesByMailboxIdInboundAllowlistBlockedAttempts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailboxId}/inbound-allowlist/bulk\n  method: post\n\
  \  operationId: postV1MailboxesByMailboxIdInboundAllowlistBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailboxId}/inbound-allowlist/{email}\n  method: delete\n  operationId: deleteV1MailboxesByMailboxIdInboundAllowlistByEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailboxes/{mailboxId}/sender-policy\n  method: patch\n  operationId: patchV1MailboxesByMailboxIdSenderPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/idempotency\n  method: get\n  operationId: getV1MessagesIdempotency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/send\n  method: post\n  operationId: postV1MessagesSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{id}\n  method: delete\n  operationId: deleteV1MessagesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{id}\n  method: get\n  operationId: getV1MessagesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{id}/approve\n  method: post\n  operationId: postV1MessagesByIdApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{id}/attachments/{idx}\n  method: get\n  operationId: getV1MessagesByIdAttachmentsByIdx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/messages/{id}/attachments/{idx}/preview\n  method: get\n  operationId: getV1MessagesByIdAttachmentsByIdxPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages/{id}/block\n  method: post\n  operationId: postV1MessagesByIdBlock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{id}/deny\n  method: post\n  operationId: postV1MessagesByIdDeny\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /v1/messages/{id}/firewall-release\n  method: post\n  operationId: postV1MessagesByIdFirewallRelease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{id}/read\n  method: post\n  operationId: postV1MessagesByIdRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{id}/release\n  method: post\n  operationId: postV1MessagesByIdRelease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{id}/reply\n  method: post\n  operationId: postV1MessagesByIdReply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{id}/report\n  method: post\n  operationId: postV1MessagesByIdReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/{id}/star\n  method: patch\n  operationId: patchV1MessagesByIdStar\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policy/overview\n  method: get\n  operationId: getV1PolicyOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recipients\n  method: get\n  operationId: getV1Recipients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recipients\n  method: post\n  operationId: postV1Recipients\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/recipients/{id}\n  method: delete\n  operationId: deleteV1RecipientsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recipients/{id}/resend\n  method: post\n  operationId: postV1RecipientsByIdResend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulator/inbound\n  method: post\n  operationId: postV1SimulatorInbound\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/suppressions\n  method: get\n  operationId: getV1Suppressions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suppressions\n  method: post\n  operationId: postV1Suppressions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/suppressions/bulk\n  method: post\n  operationId: postV1SuppressionsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/suppressions/{email}\n  method: delete\n  operationId: deleteV1SuppressionsByEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/threads/{id}\n  method: get\n  operationId: getV1ThreadsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: get\n  operationId: getV1Webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: postV1Webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: deleteV1WebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: get\n  operationId: getV1WebhooksById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: patch\n  operationId: patchV1WebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/deliveries\n  method: get\n  operationId: getV1WebhooksByIdDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}/deliveries/{delivery_id}/retry\n  method: post\n  operationId: postV1WebhooksByIdDeliveriesByDeliveryIdRetry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/rotate-secret\n  method: post\n  operationId: postV1WebhooksByIdRotateSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/test\n  method: post\n  operationId: postV1WebhooksByIdTest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/replylayer-ai/agentic-access/replylayer-ai-agentic-access.yml
summary_line: 98 operations · 64 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Email
- Security
- Automation
- Software-as-a-Service
- Communications
---
