---
acting_count: 70
action_class_counts:
  acting: 70
  connected: 29
api_specs:
- filename: fluidrecall-com-accounts-api-openapi.yml
  format: yaml
  label: Fluid Recall Accounts API
  slug: fluidrecall-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-accounts-api-openapi.yml
- filename: fluidrecall-com-admin-api-openapi.yml
  format: yaml
  label: Fluid Recall Admin API
  slug: fluidrecall-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-admin-api-openapi.yml
- filename: fluidrecall-com-agent-api-openapi.yml
  format: yaml
  label: Fluid Recall Agent API
  slug: fluidrecall-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-agent-api-openapi.yml
- filename: fluidrecall-com-bootstrap-api-openapi.yml
  format: yaml
  label: Fluid Recall Bootstrap API
  slug: fluidrecall-com-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-bootstrap-api-openapi.yml
- filename: fluidrecall-com-cards-api-openapi.yml
  format: yaml
  label: Fluid Recall Cards API
  slug: fluidrecall-com-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-cards-api-openapi.yml
- filename: fluidrecall-com-decks-api-openapi.yml
  format: yaml
  label: Fluid Recall Decks API
  slug: fluidrecall-com-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-decks-api-openapi.yml
- filename: fluidrecall-com-dev-api-openapi.yml
  format: yaml
  label: Fluid Recall Dev API
  slug: fluidrecall-com-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-dev-api-openapi.yml
- filename: fluidrecall-com-due-api-openapi.yml
  format: yaml
  label: Fluid Recall Due API
  slug: fluidrecall-com-due-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-due-api-openapi.yml
- filename: fluidrecall-com-export-api-openapi.yml
  format: yaml
  label: Fluid Recall Export API
  slug: fluidrecall-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-export-api-openapi.yml
- filename: fluidrecall-com-feedback-api-openapi.yml
  format: yaml
  label: Fluid Recall Feedback API
  slug: fluidrecall-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-feedback-api-openapi.yml
- filename: fluidrecall-com-mailboxes-api-openapi.yml
  format: yaml
  label: Fluid Recall Mailboxes API
  slug: fluidrecall-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-mailboxes-api-openapi.yml
- filename: fluidrecall-com-messages-api-openapi.yml
  format: yaml
  label: Fluid Recall Messages API
  slug: fluidrecall-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-messages-api-openapi.yml
- filename: fluidrecall-com-plan-api-openapi.yml
  format: yaml
  label: Fluid Recall Plan API
  slug: fluidrecall-com-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-plan-api-openapi.yml
- filename: fluidrecall-com-reviews-api-openapi.yml
  format: yaml
  label: Fluid Recall Reviews API
  slug: fluidrecall-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-reviews-api-openapi.yml
- filename: fluidrecall-com-settings-api-openapi.yml
  format: yaml
  label: Fluid Recall Settings API
  slug: fluidrecall-com-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-settings-api-openapi.yml
- filename: fluidrecall-com-tokens-api-openapi.yml
  format: yaml
  label: Fluid Recall Tokens API
  slug: fluidrecall-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluidrecall-com/openapi/fluidrecall-com-tokens-api-openapi.yml
consequence_counts:
  physical: 3
  read: 29
  safety-critical: 4
  write: 63
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Fluid Recall Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/tokens/{tokenId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dev/admin/tokens/{tokenId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dev/tokens/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /tokens/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent/messages/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /dev/mailboxes/{mailboxId}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mailboxes/{mailboxId}/messages
operation_count: 99
overview: 'Fluid Recall exposes 99 API operations that an AI agent could call, of which 70 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 63 write, 3 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fluid Recall
provider_slug: fluidrecall-com
slug: fluidrecall-com-agentic-access
source_filename: fluidrecall-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/fluidrecall-com-accounts-api-openapi.yml, openapi/fluidrecall-com-admin-api-openapi.yml,\n  openapi/fluidrecall-com-agent-api-openapi.yml, openapi/fluidrecall-com-bootstrap-api-openapi.yml,\n  openapi/fluidrecall-com-cards-api-openapi.yml, openapi/fluidrecall-com-decks-api-openapi.yml,\n  openapi/fluidrecall-com-dev-api-openapi.yml, openapi/fluidrecall-com-due-api-openapi.yml,\n  openapi/fluidrecall-com-export-api-openapi.yml, openapi/fluidrecall-com-feedback-api-openapi.yml,\n  openapi/fluidrecall-com-mailboxes-api-openapi.yml, openapi/fluidrecall-com-messages-api-openapi.yml,\n  openapi/fluidrecall-com-plan-api-openapi.yml, openapi/fluidrecall-com-reviews-api-openapi.yml,\n  openapi/fluidrecall-com-settings-api-openapi.yml, openapi/fluidrecall-com-tokens-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing\
  \ this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 99\n  by_action_class:\n    acting: 70\n    connected: 29\n  by_consequence:\n    write: 63\n    read: 29\n    safety-critical: 4\n    physical: 3\n  human_in_the_loop_required: 4\noperations:\n- path: /accounts\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/metrics\n  method: get\n  operationId: adminMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/tokens/{tokenId}/revoke\n  method: post\n  operationId: adminRevokeToken\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/feedback\n  method: get\n  operationId: adminListFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/feedback/{feedbackId}\n  method: patch\n  operationId: adminUpdateFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/session/start\n  method: post\n  operationId: startSession\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/session/next\n  method: post\n  operationId: nextDue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/session/grade\n  method: post\n  operationId: gradeAndNext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/decks/inventory\n  method: post\n  operationId: inventoryDeck\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/cards/correct\n  method: post\n  operationId: correctCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/cards/bulk\n  method: post\n  operationId: agentAddCards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/decks/archive\n\
  \  method: post\n  operationId: agentArchiveDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/decks/unarchive\n  method: post\n  operationId: agentUnarchiveDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/cards/retire\n  method: post\n  operationId: agentRetireCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /agent/cards/move\n  method: post\n  operationId: agentMoveCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/cards/undo-review\n  method: post\n  operationId: agentUndoReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/decks/note\n  method: post\n  operationId: agentSetDeckNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/cards/note\n  method: post\n  operationId: agentSetCardNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/mailboxes\n  method: post\n  operationId: agentListMailboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/mailboxes/ensure\n  method: post\n  operationId: agentEnsureMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /agent/messages/list\n  method: post\n  operationId: agentListMailMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/messages/get\n  method: post\n  operationId: agentGetMailMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/messages/send\n  method: post\n  operationId: agentSendMailMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /agent/messages/reply\n  method: post\n  operationId: agentReplyMailMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/cards/unretire\n  method: post\n  operationId: agentUnretireCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bootstrap\n  method: post\n  operationId: bootstrapAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cards/{cardId}\n  method: get\n  operationId: getCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cards/{cardId}\n  method: patch\n  operationId: updateCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cards/{cardId}/retire\n  method: post\n  operationId: retireCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cards/{cardId}/unretire\n\
  \  method: post\n  operationId: unretireCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cards/{cardId}/move\n  method: post\n  operationId: moveCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cards/{cardId}/undo-review\n  method: post\n  operationId: undoReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /cards/{cardId}/reveal\n  method: post\n  operationId: revealCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decks\n  method: get\n  operationId: listDecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decks\n  method: post\n  operationId: createDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decks/{deckId}/cards\n  method: get\n  operationId: listDeckCards\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /decks/{deckId}/cards\n  method: post\n  operationId: addCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decks/{deckId}/cards/bulk\n  method: post\n  operationId: addCards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decks/{deckId}\n  method: patch\n  operationId: updateDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decks/{deckId}/archive\n  method: post\n  operationId: archiveDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decks/{deckId}/unarchive\n  method: post\n  operationId: unarchiveDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/accounts\n  method: post\n  operationId: devCreateAccount\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/bootstrap\n  method: post\n  operationId: devBootstrapAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/tokens\n  method: get\n  operationId: devListTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/tokens\n  method: post\n  operationId: devMintToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/tokens/rotate\n  method: post\n  operationId: devRotateToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/tokens/revoke\n  method: post\n  operationId: devRevokeToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dev/admin/tokens/{tokenId}/revoke\n  method: post\n  operationId: devAdminRevokeToken\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dev/decks\n  method: get\n  operationId: devListDecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/decks\n  method: post\n  operationId: devCreateDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/decks/{deckId}\n  method: patch\n  operationId: devUpdateDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/settings\n  method: get\n  operationId: devGetStudySettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/settings\n  method: patch\n  operationId: devUpdateStudySettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/decks/{deckId}/archive\n  method: post\n  operationId: devArchiveDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/decks/{deckId}/unarchive\n  method: post\n  operationId: devUnarchiveDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/decks/{deckId}/cards\n  method: get\n  operationId: devListDeckCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/decks/{deckId}/cards\n  method: post\n  operationId: devAddCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/decks/{deckId}/cards/bulk\n  method: post\n  operationId: devAddCards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/due\n  method: get\n  operationId: devListDue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/plan/new-cards\n  method: post\n  operationId: devPreviewDeadlinePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /dev/plan/new-cards/apply\n  method: post\n  operationId: devApplyDeadlinePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/due/upcoming-new\n  method: get\n  operationId: devListUpcomingNew\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/cards/{cardId}\n  method: get\n  operationId: devGetCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/cards/{cardId}\n  method: patch\n  operationId: devUpdateCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/cards/{cardId}/retire\n  method: post\n  operationId: devRetireCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/cards/{cardId}/move\n  method: post\n  operationId: devMoveCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/cards/{cardId}/undo-review\n  method: post\n  operationId: devUndoReview\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/cards/{cardId}/unretire\n  method: post\n  operationId: devUnretireCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/cards/{cardId}/reveal\n  method: post\n  operationId: devRevealCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/export/manifest\n  method:\
  \ get\n  operationId: devExportManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/export\n  method: get\n  operationId: devExportSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/reviews\n  method: post\n  operationId: devRecordReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/feedback\n  method: post\n  operationId: devSubmitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/mailboxes\n  method: get\n  operationId: devListMailboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/mailboxes\n  method: post\n  operationId: devEnsureMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/mailboxes/{mailboxId}/messages\n  method: get\n  operationId: devListMailMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/mailboxes/{mailboxId}/messages\n  method: post\n  operationId: devSendMailMessage\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dev/messages/{messageId}\n  method: get\n  operationId: devGetMailMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dev/messages/{messageId}/reply\n  method: post\n  operationId: devReplyMailMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /due\n  method: get\n  operationId: listDue\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /due/upcoming-new\n  method: get\n  operationId: listUpcomingNew\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export/manifest\n  method: get\n  operationId: exportManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export\n  method: get\n  operationId: exportSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mailboxes\n  method: get\n  operationId: listMailboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mailboxes\n  method: post\n  operationId: ensureMailbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mailboxes/{mailboxId}/messages\n  method: get\n  operationId: listMailMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mailboxes/{mailboxId}/messages\n  method: post\n  operationId: sendMailMessage\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/{messageId}\n  method: get\n  operationId: getMailMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages/{messageId}/reply\n  method: post\n  operationId: replyMailMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plan/new-cards\n  method: post\n  operationId: previewDeadlinePlan\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /plan/new-cards/apply\n  method: post\n  operationId: applyDeadlinePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reviews\n  method: post\n  operationId: recordReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings\n  method: get\n  operationId: getStudySettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /settings\n  method: patch\n  operationId: updateStudySettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens\n  method: get\n  operationId: listTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens\n  method: post\n  operationId: mintToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens/rotate\n  method: post\n  operationId: rotateToken\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tokens/revoke\n  method: post\n  operationId: revokeToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fluidrecall-com/agentic-access/fluidrecall-com-agentic-access.yml
summary_line: 99 operations · 70 acting · 4 human-in-the-loop
tags:
- Artificial Intelligence
- Education
- Free
- OpenAPI
- Recall
---
