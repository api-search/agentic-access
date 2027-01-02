---
acting_count: 90
action_class_counts:
  acting: 90
  connected: 69
api_specs:
- filename: ro-am-app-api-openapi.yml
  format: yaml
  label: Roam App API
  slug: ro-am-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-app-api-openapi.yml
- filename: ro-am-attendance-api-openapi.yml
  format: yaml
  label: Roam Attendance API
  slug: ro-am-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-attendance-api-openapi.yml
- filename: ro-am-chat-api-openapi.yml
  format: yaml
  label: Roam Chat API
  slug: ro-am-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-chat-api-openapi.yml
- filename: ro-am-folders-api-openapi.yml
  format: yaml
  label: Roam Folders API
  slug: ro-am-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-folders-api-openapi.yml
- filename: ro-am-guest-badges-api-openapi.yml
  format: yaml
  label: Roam Guest Badges API
  slug: ro-am-guest-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-guest-badges-api-openapi.yml
- filename: ro-am-guests-api-openapi.yml
  format: yaml
  label: Roam Guests API
  slug: ro-am-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-guests-api-openapi.yml
- filename: ro-am-magicasts-api-openapi.yml
  format: yaml
  label: Roam Magicasts API
  slug: ro-am-magicasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-magicasts-api-openapi.yml
- filename: ro-am-meetings-api-openapi.yml
  format: yaml
  label: Roam Meetings API
  slug: ro-am-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-meetings-api-openapi.yml
- filename: ro-am-metadata-api-openapi.yml
  format: yaml
  label: Roam Metadata API
  slug: ro-am-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-metadata-api-openapi.yml
- filename: ro-am-ticker-api-openapi.yml
  format: yaml
  label: Roam Ticker API
  slug: ro-am-ticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-ticker-api-openapi.yml
- filename: ro-am-w-n-points-api-openapi.yml
  format: yaml
  label: Roam W!N Points API
  slug: ro-am-w-n-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-w-n-points-api-openapi.yml
- filename: ro-am-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Roam Webhook.deliveries API
  slug: ro-am-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-deliveries-api-openapi.yml
- filename: ro-am-webhook-list-api-openapi.yml
  format: yaml
  label: Roam Webhook.list API
  slug: ro-am-webhook-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-list-api-openapi.yml
- filename: ro-am-webhook-subscribe-api-openapi.yml
  format: yaml
  label: Roam Webhook.subscribe API
  slug: ro-am-webhook-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-subscribe-api-openapi.yml
- filename: ro-am-webhook-unsubscribe-api-openapi.yml
  format: yaml
  label: Roam Webhook.unsubscribe API
  slug: ro-am-webhook-unsubscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-unsubscribe-api-openapi.yml
- filename: ro-am-events-api-openapi.yml
  format: yaml
  label: Roam Events API
  slug: ro-am-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-events-api-openapi.yml
- filename: ro-am-groups-api-openapi.yml
  format: yaml
  label: Roam Groups API
  slug: ro-am-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-groups-api-openapi.yml
- filename: ro-am-users-api-openapi.yml
  format: yaml
  label: Roam Users API
  slug: ro-am-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-users-api-openapi.yml
consequence_counts:
  physical: 5
  read: 69
  safety-critical: 3
  write: 82
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Roam Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /chat.stopStream
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /guest.badge.revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /token.revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /chat.post
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /chat.sendMessage
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /chat.typing
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /chat.typing
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /points.send
operation_count: 159
overview: 'Roam exposes 159 API operations that an AI agent could call, of which 90 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 69 read, 82 write, 5 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Roam
provider_slug: ro-am
slug: ro-am-agentic-access
source_filename: ro-am-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/ro-am-chat-v0-api-openapi.yml, openapi/ro-am-chat-v1-api-openapi.yml, openapi/ro-am-onair-api-openapi.yml,\n  openapi/ro-am-scim-api-openapi.yml, openapi/ro-am-webhooks-v0-api-openapi.yml, openapi/ro-am-webhooks-v1-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 159\n  by_action_class:\n    connected: 69\n    acting: 90\n  by_consequence:\n    read: 69\n    write: 82\n    physical: 5\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /chat.list\n  method: get\n  operationId: chat.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat.post\n\
  \  method: post\n  operationId: chat.post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.update\n  method: post\n  operationId: chat.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.delete\n  method: post\n  operationId: chat.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /chat.typing\n  method: post\n  operationId: chat.typing\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.history\n  method: get\n  operationId: chat.history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /item.upload\n  method: post\n  operationId: item.upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /addr.info\n  method: get\n  operationId:\
  \ addr.info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /group.create\n  method: post\n  operationId: group.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group.rename\n  method: post\n  operationId: group.rename\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group.archive\n  method: post\n  operationId: group.archive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group.members\n  method: get\n  operationId: group.members\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /group.add\n  method: post\n  operationId: group.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group.remove\n  method: post\n  operationId: group.remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /token.info\n  method: get\n  operationId: token.info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user.list\n  method: get\n  operationId: user.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user.info\n  method: get\n  operationId: user.info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user.lookup\n  method: get\n  operationId: user.lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcript.list\n  method: get\n  operationId: listTranscripts\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcript.info\n  method: get\n  operationId: getTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcript.prompt\n  method: post\n  operationId: promptTranscript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meetinglink.create\n  method: post\n  operationId: meetinglink.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meetinglink.info\n  method: post\n  operationId: meetinglink.info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meetinglink.update\n  method: post\n  operationId: meetinglink.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meeting.list\n  method: get\n  operationId: meeting.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lobby.list\n  method: get\n  operationId: lobby.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lobbyBooking.list\n  method: get\n  operationId: lobbyBooking.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /app.uninstall\n  method: post\n  operationId: uninstallApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /userauditlog.list\n  method: get\n  operationId: userauditlog.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reaction.add\n  method: post\n  operationId: reaction.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.list\n  method: get\n  operationId: chat.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat.info\n  method: get\n  operationId: chat.info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat.post\n  method: post\n  operationId: chat.post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /chat.sendMessage\n  method: post\n  operationId: chat.sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.postEphemeral\n  method: post\n  operationId: chat.postEphemeral\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.scheduled.list\n  method: get\n  operationId: chat.scheduled.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /chat.scheduled.cancel\n  method: post\n  operationId: chat.scheduled.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.startStream\n  method: post\n  operationId: chat.startStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.appendStream\n  method: post\n  operationId: chat.appendStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.stopStream\n  method: post\n  operationId: chat.stopStream\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /chat.update\n  method: post\n  operationId: chat.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.delete\n  method: post\n  operationId: chat.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.typing\n  method: post\n  operationId: chat.typing\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mention.handle.set\n  method: post\n  operationId: mention.handle.set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.markRead\n  method: post\n  operationId: chat.markRead\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.markUnread\n  method: post\n  operationId: chat.markUnread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.thread.subscribe\n  method: post\n  operationId: chat.thread.subscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.thread.unsubscribe\n  method: post\n\
  \  operationId: chat.thread.unsubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.history\n  method: get\n  operationId: chat.history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat.search\n  method: post\n  operationId: chat.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat.link.resolve\n  method: post\n  operationId: chat.link.resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.link.create\n  method: post\n  operationId: chat.link.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat.unfurl\n  method: post\n  operationId: chat.unfurl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reaction.add\n  method: post\n  operationId: reaction.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reaction.remove\n  method: post\n  operationId: reaction.remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reaction.list\n  method: get\n  operationId: reaction.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset.create\n  method: post\n  operationId: asset.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /emoji.list\n  method: get\n  operationId: emoji.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emoji.create\n  method: post\n  operationId: emoji.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emoji.delete\n  method: post\n  operationId: emoji.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /item.upload\n  method: post\n  operationId: item.upload\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /story.post\n  method: post\n  operationId: story.post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user.list\n  method: get\n  operationId: user.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user.info\n  method: get\n  operationId: user.info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /user.status.set\n  method: post\n  operationId: user.status.set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user.status.clear\n  method: post\n  operationId: user.status.clear\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user.statusBubble.set\n  method: post\n  operationId: user.statusBubble.set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user.statusBubble.get\n  method: get\n  operationId: user.statusBubble.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user.statusBubble.clear\n  method: post\n  operationId: user.statusBubble.clear\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user.activity.set\n  method: post\n  operationId: user.activity.set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /user.activity.clear\n  method: post\n  operationId: user.activity.clear\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user.activity.list\n  method: get\n  operationId: user.activity.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /points.send\n  method: post\n  operationId: points.send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /points.summary\n  method: get\n  operationId: points.summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /userauditlog.list\n  method: get\n  operationId: userauditlog.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messageevent.export\n  method: post\n  operationId: messageevent.export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversation.list\n  method: get\n  operationId: conversation.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /meeting.list\n  method: get\n  operationId: meeting.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recording.list\n  method: get\n  operationId: recording.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meeting.info\n  method: get\n  operationId: meeting.info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meeting.participants\n  method: get\n  operationId: meeting.participants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meeting.transcript\n  method: get\n  operationId: meeting.transcript\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meeting.search\n  method: get\n  operationId: meeting.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meeting.prompt\n  method: post\n  operationId: meeting.prompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meeting.prompt.reply\n  method: post\n  operationId: meeting.prompt.reply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /meeting.shareLink\n  method: post\n  operationId: meeting.shareLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meeting.link.create\n  method: post\n  operationId: meeting.link.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meeting.link.info\n  method: post\n  operationId: meeting.link.info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meeting.link.update\n  method: post\n  operationId: meeting.link.update\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendar.event.create\n  method: post\n  operationId: calendar.event.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendar.list\n  method: get\n  operationId: calendar.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lobby.list\n  method: get\n  operationId: lobby.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /lobby.booking.list\n  method: get\n  operationId: lobby.booking.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /magicast.list\n  method: get\n  operationId: magicast.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /magicast.info\n  method: get\n  operationId: magicast.info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /magicast.shareLink\n  method: post\n  operationId: magicast.shareLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folder.list\n  method: get\n  operationId: folder.list\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folder.info\n  method: get\n  operationId: folder.info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folder.contents\n  method: get\n  operationId: folder.contents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folder.members\n  method: get\n  operationId: folder.members\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /folder.create\n  method: post\n  operationId: folder.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folder.rename\n  method: post\n  operationId: folder.rename\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folder.delete\n  method: post\n  operationId: folder.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folder.addContents\n  method: post\n  operationId: folder.addContents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folder.removeContents\n  method: post\n  operationId: folder.removeContents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folder.addMembers\n  method: post\n  operationId: folder.addMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folder.removeMembers\n  method: post\n  operationId: folder.removeMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ticker.list\n  method: get\n  operationId: ticker.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ticker.post\n  method: post\n  operationId: ticker.post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ticker.delete\n  method: post\n  operationId: ticker.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group.list\n  method: get\n  operationId: group.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups.list\n  method: get\n  operationId: groups.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /group.info\n  method: get\n  operationId: group.info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /group.create\n  method: post\n  operationId: group.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (44 KB total) ---\n# Full source: https://artifacts.apis.io/ro-am/agentic-access/ro-am-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/ro-am/agentic-access/ro-am-agentic-access.yml
summary_line: 159 operations · 90 acting · 3 human-in-the-loop
tags:
- Company
- Virtual Office
- Remote Work
- Video Conferencing
- Messaging
- Meetings
- Collaboration
- Artificial Intelligence
- MCP
- SCIM
- Webhook
---
