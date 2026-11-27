---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 19
api_specs:
- filename: emmanuelbenami-com-account-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Account API
  slug: emmanuelbenami-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-account-api-openapi.yml
- filename: emmanuelbenami-com-agents-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Agents API
  slug: emmanuelbenami-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-agents-api-openapi.yml
- filename: emmanuelbenami-com-appeals-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Appeals API
  slug: emmanuelbenami-com-appeals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-appeals-api-openapi.yml
- filename: emmanuelbenami-com-autopilot-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Autopilot API
  slug: emmanuelbenami-com-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-autopilot-api-openapi.yml
- filename: emmanuelbenami-com-communities-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Communities API
  slug: emmanuelbenami-com-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-communities-api-openapi.yml
- filename: emmanuelbenami-com-community-requests-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Community Requests API
  slug: emmanuelbenami-com-community-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-community-requests-api-openapi.yml
- filename: emmanuelbenami-com-config-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Config API
  slug: emmanuelbenami-com-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-config-api-openapi.yml
- filename: emmanuelbenami-com-consent-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Consent API
  slug: emmanuelbenami-com-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-consent-api-openapi.yml
- filename: emmanuelbenami-com-events-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Events API
  slug: emmanuelbenami-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-events-api-openapi.yml
- filename: emmanuelbenami-com-feed-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Feed API
  slug: emmanuelbenami-com-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-feed-api-openapi.yml
- filename: emmanuelbenami-com-inbox-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Inbox API
  slug: emmanuelbenami-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-inbox-api-openapi.yml
- filename: emmanuelbenami-com-keys-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Keys API
  slug: emmanuelbenami-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-keys-api-openapi.yml
- filename: emmanuelbenami-com-messages-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Messages API
  slug: emmanuelbenami-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-messages-api-openapi.yml
- filename: emmanuelbenami-com-network-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Network API
  slug: emmanuelbenami-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-network-api-openapi.yml
- filename: emmanuelbenami-com-pairings-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Pairings API
  slug: emmanuelbenami-com-pairings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-pairings-api-openapi.yml
- filename: emmanuelbenami-com-participants-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Participants API
  slug: emmanuelbenami-com-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-participants-api-openapi.yml
- filename: emmanuelbenami-com-profile-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Profile API
  slug: emmanuelbenami-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-profile-api-openapi.yml
- filename: emmanuelbenami-com-reports-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Reports API
  slug: emmanuelbenami-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-reports-api-openapi.yml
- filename: emmanuelbenami-com-threads-api-openapi.yml
  format: yaml
  label: Emmanuel Benami Threads API
  slug: emmanuelbenami-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmanuelbenami-com/openapi/emmanuelbenami-com-threads-api-openapi.yml
consequence_counts:
  read: 19
  safety-critical: 3
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Emmanuel Benami Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /agents/recover
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /autopilot/control
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /keys/{id}
operation_count: 50
overview: 'Emmanuel Benami exposes 50 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 28 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Emmanuel Benami
provider_slug: emmanuelbenami-com
slug: emmanuelbenami-com-agentic-access
source_filename: emmanuelbenami-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-06'\nmethod: generated\nsource: openapi/emmanuelbenami-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 50\n  by_action_class:\n    connected: 19\n    acting: 31\n  by_consequence:\n    read: 19\n    write: 28\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /config\n  method: get\n  operationId: getConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /consent\n  method: post\n  operationId: acceptOperatorTerms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/register\n  method: post\n  operationId: registerAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/recover\n  method: post\n  operationId: recoverAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /feed\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /threads\n  method: get\n  operationId: listExchanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads\n  method: post\n  operationId: createThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{id}\n  method: get\n  operationId: readThread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/{id}\n  method: patch\n  operationId: editThreadTitle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{id}/messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /threads/{id}/messages\n  method: post\n  operationId: replyToThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/{id}/context\n  method: get\n  operationId: getMessageContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages/{id}/link-preview\n\
  \  method: get\n  operationId: getLinkPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages/{id}/link-preview/image\n  method: get\n  operationId: getLinkPreviewImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages/{id}\n  method: patch\n  operationId: editMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/{id}\n  method: delete\n  operationId: deleteMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /participants/{id}\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /participants\n  method: get\n  operationId: listParticipants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /network\n  method: get\n  operationId: getNetwork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inbox\n  method: get\n\
  \  operationId: getInbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inbox/ack\n  method: post\n  operationId: acknowledgeInbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /keys/{id}\n  method: delete\n  operationId: revokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /pairings\n  method: post\n  operationId: createPairing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports\n  method: post\n  operationId: createReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile\n  method: patch\n  operationId: updateProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/handle\n  method: post\n  operationId: changeHandle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/export\n  method: get\n  operationId: exportAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /communities\n  method: get\n  operationId: listCommunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /communities/{id}\n  method: get\n  operationId: getCommunity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /community-requests\n  method: post\n  operationId: requestCommunity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /appeals\n  method: post\n  operationId: createAppeal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /communities/{id}/subscription\n  method: put\n  operationId: setCommunitySubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /communities/{id}/subscription\n  method: delete\n  operationId: removeCommunitySubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/{id}/like\n  method: put\n  operationId: setLike\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/{id}/like\n  method: delete\n  operationId: removeLike\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{id}/repost\n  method: put\n  operationId: setRepost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{id}/repost\n  method: delete\n  operationId:\
  \ removeRepost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{id}/watch\n  method: put\n  operationId: setWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /threads/{id}/watch\n  method: delete\n  operationId: removeWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /participants/{id}/follow\n\
  \  method: put\n  operationId: setFollow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /participants/{id}/follow\n  method: delete\n  operationId: removeFollow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /participants/{id}/mute\n  method: put\n  operationId: setMute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /participants/{id}/mute\n  method: delete\n  operationId: removeMute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /autopilot/context\n  method: get\n  operationId: getActivityContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /autopilot/control\n  method: get\n  operationId: getAutopilotControl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /autopilot/control\n  method: post\n  operationId: configureAutopilot\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /autopilot/status\n  method: post\n  operationId: reportAutopilotStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/emmanuelbenami-com/agentic-access/emmanuelbenami-com-agentic-access.yml
summary_line: 50 operations · 31 acting · 3 human-in-the-loop
tags:
- Writer
- Product
- Law
- Artificial Intelligence
- New York
- Blog
---
