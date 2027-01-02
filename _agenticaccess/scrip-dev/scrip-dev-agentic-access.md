---
acting_count: 61
action_class_counts:
  acting: 61
  connected: 72
api_specs:
- filename: scrip-dev-assets-api-openapi.yml
  format: yaml
  label: Scrip Assets API
  slug: scrip-dev-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-assets-api-openapi.yml
- filename: scrip-dev-automations-api-openapi.yml
  format: yaml
  label: Scrip Automations API
  slug: scrip-dev-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-automations-api-openapi.yml
- filename: scrip-dev-events-api-openapi.yml
  format: yaml
  label: Scrip Events API
  slug: scrip-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-events-api-openapi.yml
- filename: scrip-dev-folders-api-openapi.yml
  format: yaml
  label: Scrip Folders API
  slug: scrip-dev-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-folders-api-openapi.yml
- filename: scrip-dev-fulfillment-accounts-api-openapi.yml
  format: yaml
  label: Scrip Fulfillment Accounts API
  slug: scrip-dev-fulfillment-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-fulfillment-accounts-api-openapi.yml
- filename: scrip-dev-groups-api-openapi.yml
  format: yaml
  label: Scrip Groups API
  slug: scrip-dev-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-groups-api-openapi.yml
- filename: scrip-dev-journal-entries-api-openapi.yml
  format: yaml
  label: Scrip Journal Entries API
  slug: scrip-dev-journal-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-journal-entries-api-openapi.yml
- filename: scrip-dev-participants-api-openapi.yml
  format: yaml
  label: Scrip Participants API
  slug: scrip-dev-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-participants-api-openapi.yml
- filename: scrip-dev-programs-api-openapi.yml
  format: yaml
  label: Scrip Programs API
  slug: scrip-dev-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-programs-api-openapi.yml
- filename: scrip-dev-redemptions-api-openapi.yml
  format: yaml
  label: Scrip Redemptions API
  slug: scrip-dev-redemptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-redemptions-api-openapi.yml
- filename: scrip-dev-reporting-api-openapi.yml
  format: yaml
  label: Scrip Reporting API
  slug: scrip-dev-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-reporting-api-openapi.yml
- filename: scrip-dev-reward-sources-api-openapi.yml
  format: yaml
  label: Scrip Reward Sources API
  slug: scrip-dev-reward-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-reward-sources-api-openapi.yml
- filename: scrip-dev-rewards-api-openapi.yml
  format: yaml
  label: Scrip Rewards API
  slug: scrip-dev-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-rewards-api-openapi.yml
- filename: scrip-dev-rules-api-openapi.yml
  format: yaml
  label: Scrip Rules API
  slug: scrip-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-rules-api-openapi.yml
- filename: scrip-dev-tiers-api-openapi.yml
  format: yaml
  label: Scrip Tiers API
  slug: scrip-dev-tiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-tiers-api-openapi.yml
- filename: scrip-dev-transfers-api-openapi.yml
  format: yaml
  label: Scrip Transfers API
  slug: scrip-dev-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-transfers-api-openapi.yml
- filename: scrip-dev-webhook-events-api-openapi.yml
  format: yaml
  label: Scrip Webhook events API
  slug: scrip-dev-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-webhook-events-api-openapi.yml
- filename: scrip-dev-webhooks-api-openapi.yml
  format: yaml
  label: Scrip Webhooks API
  slug: scrip-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-webhooks-api-openapi.yml
- filename: scrip-dev-rulesets-api-openapi.yml
  format: yaml
  label: Scrip Rulesets API
  slug: scrip-dev-rulesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrip-dev/openapi/scrip-dev-rulesets-api-openapi.yml
consequence_counts:
  physical: 4
  read: 72
  write: 57
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Scrip Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/programs/{program_id}/rule-sets/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/programs/{program_id}/rule-sets/{rule_set_id}/rules/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhook-endpoints/{webhook_endpoint_id}/test
operation_count: 133
overview: 'Scrip exposes 133 API operations that an AI agent could call, of which 61 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 72 read, 57 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Scrip
provider_slug: scrip-dev
slug: scrip-dev-agentic-access
source_filename: scrip-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scrip-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 133\n  by_action_class:\n    connected: 72\n    acting: 61\n  by_consequence:\n    read: 72\n    write: 57\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/assets\n  method: get\n  operationId: listAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets\n  method: post\n  operationId: createAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{asset_id}\n  method: get\n  operationId: getAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{asset_id}\n  method: patch\n  operationId: updateAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: post\n  operationId: createEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/batch\n  method: post\n  operationId: createEventBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/retry\n  method: post\n  operationId: retryEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_id}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}/impact\n  method: get\n  operationId: getEventImpact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}/reverse\n  method: post\n  operationId: reverseEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/folders\n  method: get\n  operationId: listFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folders\n  method: post\n  operationId: createFolder\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/folders/{folder_id}\n  method: get\n  operationId: getFolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folders/{folder_id}\n  method: patch\n  operationId: updateFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fulfillment-accounts\n  method: get\n  operationId: listFulfillmentAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fulfillment-accounts/{fulfillment_account_id}\n  method: get\n  operationId: getFulfillmentAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fulfillment-accounts/{fulfillment_account_id}/products\n  method: get\n  operationId: listFulfillmentAccountProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups\n  method: get\n  operationId: listGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups\n  method: post\n  operationId: createGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{group_id}\n  method: get\n  operationId: getGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups/{group_id}\n  method: patch\n  operationId: updateGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{group_id}/activity/state-history\n  method: get\n  operationId: listGroupStateHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups/{group_id}/balances\n\
  \  method: get\n  operationId: listGroupBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups/{group_id}/balances/lots\n  method: get\n  operationId: listGroupLots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups/{group_id}/balances/operations\n  method: post\n  operationId: applyGroupBalanceOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{group_id}/members\n  method: get\n  operationId: listGroupMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups/{group_id}/members\n  method: post\n  operationId: addGroupMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{group_id}/members/{participant_id}\n  method: delete\n  operationId: removeGroupMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{group_id}/members/{participant_id}\n  method: patch\n  operationId: updateGroupMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{group_id}/statement\n  method: get\n  operationId: getGroupStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/journal-entries\n  method: get\n  operationId: listJournalEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/journal-entries/{journal_entry_id}\n  method: get\n  operationId: getJournalEntry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants\n  method: get\n  operationId: listParticipants\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants\n  method: post\n  operationId: createParticipant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/participants/{participant_id}\n  method: get\n  operationId: getParticipant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants/{participant_id}\n  method: patch\n  operationId: updateParticipant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/participants/{participant_id}/activity/events\n  method: get\n  operationId: listParticipantEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants/{participant_id}/activity/history\n  method: get\n  operationId: listParticipantActivityHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants/{participant_id}/activity/state-history\n  method: get\n  operationId: listParticipantStateHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants/{participant_id}/balances\n  method: get\n  operationId: listParticipantBalances\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants/{participant_id}/balances/lots\n  method: get\n  operationId: listParticipantLots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants/{participant_id}/balances/operations\n  method: post\n  operationId: applyParticipantBalanceOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/participants/{participant_id}/redemptions\n  method: get\n  operationId: listParticipantRedemptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/participants/{participant_id}/redemptions\n  method: post\n  operationId: createRedemption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/participants/{participant_id}/redemptions/items\n  method: post\n  operationId: createRedemptionItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/participants/{participant_id}/state/tiers\n  method: get\n  operationId: listParticipantTiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants/{participant_id}/state/tiers/{tier_key}\n  method: delete\n  operationId: deleteParticipantTier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/participants/{participant_id}/state/tiers/{tier_key}\n  method: get\n  operationId: getParticipantTier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants/{participant_id}/state/tiers/{tier_key}\n  method: put\n  operationId: setParticipantTier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/participants/{participant_id}/statement\n  method: get\n  operationId: getParticipantStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs\n  method: get\n  operationId: listPrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs\n  method: post\n  operationId: createProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}\n  method: get\n  operationId: getProgram\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}\n  method: patch\n  operationId: updateProgram\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/assets\n  method: get\n  operationId: listProgramAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/assets\n  method: post\n  operationId: addProgramAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/assets/{asset_id}/burn\n  method: post\n  operationId: burnProgramAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/automations\n  method: get\n  operationId: listAutomations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/automations\n  method: post\n  operationId: createAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/automations/{automation_id}\n  method: get\n  operationId: getAutomation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/automations/{automation_id}\n  method: patch\n  operationId: updateAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/automations/{automation_id}/cancel\n  method: post\n  operationId: cancelAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/automations/{automation_id}/subscriptions\n  method: get\n  operationId: listAutomationSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/balances\n  method: get\n  operationId: listProgramBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/balances/fund\n  method: post\n  operationId: fundProgramAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/programs/{program_id}/history\n  method: get\n  operationId: listProgramHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/reward-sources\n  method: get\n  operationId: listRewardSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/reward-sources\n  method: post\n  operationId: createRewardSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/reward-sources/{reward_source_id}\n  method: get\n  operationId: getRewardSource\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/reward-sources/{reward_source_id}\n  method: patch\n  operationId: updateRewardSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/reward-sources/{reward_source_id}/product-settings\n  method: get\n  operationId: listRewardSourceProductSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/reward-sources/{reward_source_id}/product-settings/{product_id}\n  method: delete\n  operationId: deleteRewardSourceProductSetting\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/reward-sources/{reward_source_id}/product-settings/{product_id}\n  method: put\n  operationId: setRewardSourceProductSetting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/rewards\n  method: get\n  operationId: listRewards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/rewards\n  method: post\n  operationId:\
  \ createReward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/rewards/{reward_id}\n  method: get\n  operationId: getReward\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/rewards/{reward_id}\n  method: patch\n  operationId: updateReward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/rewards/{reward_id}/redemptions\n  method: get\n  operationId:\
  \ listRewardRedemptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/rule-configuration\n  method: get\n  operationId: getRuleConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/rule-configuration/analysis\n  method: post\n  operationId: analyzeRuleConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/rule-configuration/apply\n  method: post\n  operationId: applyRuleConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/rule-configuration/preview\n  method: post\n  operationId: previewRuleConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/rule-configuration/revisions\n  method: get\n  operationId: listRuleConfigurationRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/rule-configuration/revisions/{version}\n  method: get\n  operationId: getRuleConfigurationRevision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/programs/{program_id}/rule-configuration/revisions/{version}/rollback/preview\n  method: post\n  operationId: previewRuleConfigurationRollback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/rule-sets\n  method: get\n  operationId: listRuleSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/rule-sets\n  method: post\n  operationId: createRuleSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/rule-sets/order\n  method: put\n  operationId:\
  \ reorderRuleSets\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/rule-sets/{rule_set_id}\n  method: get\n  operationId: getRuleSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/rule-sets/{rule_set_id}\n  method: patch\n  operationId: updateRuleSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/rule-sets/{rule_set_id}/move\n\
  \  method: post\n  operationId: moveRuleSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/rule-sets/{rule_set_id}/rules/order\n  method: put\n  operationId: reorderRulesInSet\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/statement\n  method: get\n  operationId: getProgramStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/programs/{program_id}/tiers\n  method: get\n  operationId: listTiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/tiers\n  method: post\n  operationId: createTier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/programs/{program_id}/tiers/{tier_key}\n  method: get\n  operationId: getTier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programs/{program_id}/tiers/{tier_key}\n  method: patch\n  operationId: updateTier\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/redemptions/{redemption_id}\n  method: get\n  operationId: getRedemption\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/redemptions/{redemption_id}/cancel\n  method: post\n  operationId: cancelRedemption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/redemptions/{redemption_id}/claim-link\n  method: post\n  operationId: createRedemptionClaimLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/redemptions/{redemption_id}/complete\n  method: post\n  operationId: completeRedemption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/redemptions/{redemption_id}/fail\n  method: post\n  operationId: failRedemption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/redemptions/{redemption_id}/reverse\n\
  \  method: post\n  operationId: reverseRedemption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reports/expiration-schedule\n  method: get\n  operationId: getExpirationSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/failure-causes\n  method: get\n  operationId: listEventFailureCauses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/fulfillment-cost\n  method: get\n  operationId: getFulfillmentCostReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/reports/ledger-summary\n  method: get\n  operationId: getLedgerSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/liability\n  method: get\n  operationId: getLiabilityReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/liability-rollforward\n  method: get\n  operationId: getLiabilityRollforward\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/program-activity\n  method: get\n  operationId: getProgramActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32\
  \ KB (38 KB total) ---\n# Full source: https://artifacts.apis.io/scrip-dev/agentic-access/scrip-dev-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/scrip-dev/agentic-access/scrip-dev-agentic-access.yml
summary_line: 133 operations · 61 acting
tags:
- Rewards
- Loyalty
- Fintech
- Platform
---
