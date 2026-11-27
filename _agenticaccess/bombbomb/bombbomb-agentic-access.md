---
acting_count: 58
action_class_counts:
  acting: 58
  connected: 57
api_specs:
- filename: bombbomb-accounts-api-openapi.yml
  format: yaml
  label: BombBomb Accounts API
  slug: bombbomb-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-accounts-api-openapi.yml
- filename: bombbomb-automations-api-openapi.yml
  format: yaml
  label: BombBomb Automations API
  slug: bombbomb-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-automations-api-openapi.yml
- filename: bombbomb-contacts-api-openapi.yml
  format: yaml
  label: BombBomb Contacts API
  slug: bombbomb-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-contacts-api-openapi.yml
- filename: bombbomb-curriculum-api-openapi.yml
  format: yaml
  label: BombBomb Curriculum API
  slug: bombbomb-curriculum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-curriculum-api-openapi.yml
- filename: bombbomb-emails-api-openapi.yml
  format: yaml
  label: BombBomb Emails API
  slug: bombbomb-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-emails-api-openapi.yml
- filename: bombbomb-files-api-openapi.yml
  format: yaml
  label: BombBomb Files API
  slug: bombbomb-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-files-api-openapi.yml
- filename: bombbomb-forms-api-openapi.yml
  format: yaml
  label: BombBomb Forms API
  slug: bombbomb-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-forms-api-openapi.yml
- filename: bombbomb-integrations-api-openapi.yml
  format: yaml
  label: BombBomb Integrations API
  slug: bombbomb-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-integrations-api-openapi.yml
- filename: bombbomb-lists-api-openapi.yml
  format: yaml
  label: BombBomb Lists API
  slug: bombbomb-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-lists-api-openapi.yml
- filename: bombbomb-orders-api-openapi.yml
  format: yaml
  label: BombBomb Orders API
  slug: bombbomb-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-orders-api-openapi.yml
- filename: bombbomb-prompts-api-openapi.yml
  format: yaml
  label: BombBomb Prompts API
  slug: bombbomb-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-prompts-api-openapi.yml
- filename: bombbomb-socials-api-openapi.yml
  format: yaml
  label: BombBomb Socials API
  slug: bombbomb-socials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-socials-api-openapi.yml
- filename: bombbomb-teams-api-openapi.yml
  format: yaml
  label: BombBomb Teams API
  slug: bombbomb-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-teams-api-openapi.yml
- filename: bombbomb-users-api-openapi.yml
  format: yaml
  label: BombBomb Users API
  slug: bombbomb-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-users-api-openapi.yml
- filename: bombbomb-utilities-api-openapi.yml
  format: yaml
  label: BombBomb Utilities API
  slug: bombbomb-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-utilities-api-openapi.yml
- filename: bombbomb-videos-api-openapi.yml
  format: yaml
  label: BombBomb Videos API
  slug: bombbomb-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-videos-api-openapi.yml
- filename: bombbomb-webhooks-api-openapi.yml
  format: yaml
  label: BombBomb Webhooks API
  slug: bombbomb-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bombbomb/openapi/bombbomb-webhooks-api-openapi.yml
consequence_counts:
  physical: 12
  read: 57
  safety-critical: 1
  write: 45
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: BombBomb Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /accounts/apikey
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /emails/quicksend
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /orders/templates/images
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /prompt
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /prompt/{id}/sendit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /socials/client/sendMechanism
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /socials/client/sendMechanisms
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /socials/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /socials/send/retry
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /team/{teamId}/jericho
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /team/{teamId}/jericho/{jerichoId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /team/{teamId}/jericho/{jerichoId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhook/test
operation_count: 115
overview: 'BombBomb exposes 115 API operations that an AI agent could call, of which 58 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 57 read, 45 write, 12 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BombBomb
provider_slug: bombbomb
slug: bombbomb-agentic-access
source_filename: bombbomb-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/bombbomb-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 115\n  by_action_class:\n    acting: 58\n    connected: 57\n  by_consequence:\n    write: 45\n    read: 57\n    safety-critical: 1\n    physical: 12\n  human_in_the_loop_required: 1\noperations:\n- path: /account/profile/\n  method: post\n  operationId: UpdateProfileData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: get\n  operationId:\
  \ AccountDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: post\n  operationId: CreateAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/apikey\n  method: put\n  operationId: ResetApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /accounts/purchaseable\n\
  \  method: get\n  operationId: SubscriptionPurchaseAllowed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/stats\n  method: get\n  operationId: GetClientStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{clientId}/country\n  method: get\n  operationId: GetUserCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /automation/{dripId}/dripdrop/{dripDropId}/stats\n  method: get\n  operationId: GetDripDropStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - automation:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /automation/{id}/scheduling/status\n  method: get\n  operationId: GetSchedulingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - automation:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /automation/{id}/stats\n  method: get\n  operationId: GetDripStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - automation:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaign/{campaignId}/content/alternate\n  method: get\n  operationId: GetAlternateCampaignContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/contact/information\n  method: get\n  operationId: GetClientContactInformation\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - account:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact/{id}\n  method: get\n  operationId: GetContactById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contact:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/\n  method: post\n  operationId: AddNewContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contact:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/custom_fields/\n  method: get\n  operationId: GetCustomFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contact:manage\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /contacts/custom_fields/\n  method: post\n  operationId: AddNewCustomField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contact:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/delete\n  method: put\n  operationId: DeleteContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contact:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/import_csv\n  method: post\n  operationId: AddContactsCSV\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contact:manage\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/paste\n  method: post\n  operationId: AddPastedContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contact:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /csv-to-object\n  method: post\n  operationId: CSVToObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contact:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /curricula/\n  method: get\n  operationId:\
  \ GetCurricula\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - curriculum:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /curriculum/getForUserWithProgress\n  method: get\n  operationId: GetUserCurriculumWithProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - curriculum:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails/livefire\n  method: get\n  operationId: GetLiveFireData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails/print\n  method: post\n  operationId: CreatePrintingPressEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - email:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emails/quicksend\n  method: get\n  operationId: GetVideoQuickSenderData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails/quicksend\n  method: post\n  operationId: VideoQuickSender\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - email:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emails/quicksend/settings\n  method: post\n  operationId: SaveQuickSenderSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - email:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emails/quicksend/templates\n  method: get\n  operationId: GetQuickSendTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails/templates\n  method: get\n  operationId: GetAllTemplatesForCurrentUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails/templates/{templateId}/html\n  method: get\n  operationId: GetTemplateHtmlForTemplateId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /emails/{emailId}/tracking\n  method: get\n  operationId: GetEmailTracking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails/{emailId}/tracking/hourly\n  method: get\n  operationId: GetHourlyEmailTracking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails/{emailId}/tracking/interactions\n  method: get\n  operationId: GetEmailTrackingInteractions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files\n  method: get\n  operationId: DocHostList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   scope:\n    - file:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files\n  method: post\n  operationId: DocHostUploadV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - file:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/images/paged\n  method: get\n  operationId: GetHostedImagesPaged\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - file:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{docId}\n  method: get\n  operationId: DocHostGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - file:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{docId}\n  method: delete\n  operationId:\
  \ DocHostDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - file:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /forms/{id}/tracking/export\n  method: get\n  operationId: GetFormTrackingAsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - form:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations\n  method: post\n  operationId: ConnectIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - automation:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations\n\
  \  method: delete\n  operationId: DeleteIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - automation:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/health/{code}\n  method: get\n  operationId: GetIntegrationHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - all:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/pageComponents\n  method: get\n  operationId: GetIntegrationPageComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - all:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/sync\n  method: get\n  operationId: SyncUsersIntegratedLists\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - automation:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/\n  method: get\n  operationId: GetAllLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - list:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/\n  method: post\n  operationId: AddNewList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - list:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lists/{listId}/clear\n  method: put\n  operationId: ClearList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contact:manage\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lists/{listId}/copy\n  method: post\n  operationId: CopyListContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contact:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lists/{listId}/suppress\n  method: put\n  operationId: SuppressAllInList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - contact:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauthclient\n  method: get\n  operationId: GetOAuthClients\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - settings:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauthclient\n  method: post\n  operationId: CreateOAuthClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - settings:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauthclient/{id}\n  method: delete\n  operationId: DeleteOAuthClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - settings:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/templates/images\n  method:\
  \ delete\n  operationId: TemplateAssetDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - order:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompt\n  method: post\n  operationId: CreateVideoEmailPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - email:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompt/\n  method: get\n  operationId: GetVideoEmailPrompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - email:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prompt/pending\n  method: get\n  operationId: GetPendingVideoEmailPrompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prompt/{id}\n  method: get\n  operationId: GetVideoEmailPrompt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prompt/{id}/response\n  method: post\n  operationId: RespondToVideoEmailPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompt/{id}/sendit\n  method:\
  \ post\n  operationId: SendPromptImmediately\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompts/bots\n  method: get\n  operationId: GetPromptBots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prompts/bots\n  method: post\n  operationId: CreatePromptBot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - email:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /prompts/bots/{id}\n  method: put\n  operationId: UpdatePromptBot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - email:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompts/campaigns/sync\n  method: post\n  operationId: SyncPromptSubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - account:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompts/campaigns/{clientGroupId}\n  method: put\n  operationId: UpdatePromptCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - email:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompts/{id}\n  method: put\n  operationId: UpdatePrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - email:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prompts/{id}/content\n  method: put\n  operationId: UpdatePromptTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - email:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /prompts/{userId}/campaigns\n  method: get\n  operationId: GetPromptCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - email:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /socials/authorizations\n  method: get\n  operationId: GetSocialAuthorizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - settings:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /socials/client/sendMechanism\n  method: put\n  operationId: UpdateClientGroupSendMechanism\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - settings:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /socials/client/sendMechanisms\n  method: put\n  operationId: UpdateClientGroupsSendMechanism\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - settings:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /socials/content\n  method: post\n  operationId: PostSocialContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - settings:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /socials/content\n  method: put\n  operationId: UpdateSocialContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - settings:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /socials/facebook/pages\n  method: get\n  operationId: GetFacebookPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - settings:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /socials/facebook/pages\n  method: put\n  operationId: UpdateFacebookPages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - settings:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /socials/profile\n  method: get\n  operationId: GetSocialProfileProperties\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - settings:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /socials/properties\n  method: get\n  operationId: GetSocialArticleProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - settings:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /socials/send\n  method: post\n  operationId: SendSocial\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - settings:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /socials/send/retry\n  method: post\n  operationId: RetrySocialSend\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    scope:\n    - settings:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /socials/{promptId}/stats\n  method: get\n  operationId: GetSocialStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - account:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spec\n  method: get\n  operationId: GetSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/assets/\n  method: get\n  operationId: GetClientGroupAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - team:read\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /team/associations/\n  method: get\n  operationId: GetAllClientGroupAssociations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - team:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/promptOverview\n  method: get\n  operationId: GetPromptOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - team:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/{clientGroupId}/campaign\n  method: get\n  operationId: GetTeamPromptCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - team:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/{clientGroupId}/campaign/stats\n  method: get\n  operationId: GetTeamPromptAggregateStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - team:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/{month}/{year}/monthStats\n  method: get\n  operationId: GetPromptMonthlyStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - team:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/{teamId}\n  method: post\n  operationId: UpdateTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - team:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team/{teamId}/jericho\n  method: get\n  operationId: GetJerichoSends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - team:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/{teamId}/jericho\n\
  \  method: post\n  operationId: QueueJerichoSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - automation:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team/{teamId}/jericho/{jerichoId}\n  method: put\n  operationId: UpdateJerichoPromptSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - team:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team/{teamId}/jericho/{jerichoId}\n  method: delete\n  operationId: CancelJerichoSend\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - team:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team/{teamId}/jericho/{jerichoId}/performance\n  method: get\n  operationId: GetJerichoStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - team:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/{teamId}/member\n  method: post\n  operationId: AddTeamMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - team:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /team/{teamId}/member\n  method: put\n  operationId: UpdateTeamMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - team:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team/{teamId}/member/{userId}\n  method: delete\n  operationId: RemoveMemberFromTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - team:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team/{teamId}/members\n  method: get\n  operationId: GetPagedClientGroupMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - team:read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/{teamId}/members\n  method: post\n  operationId: AddUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - team:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team/{teamId}/members/csv\n  method: post\n  operationId: AddUsersFromCsv\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - team:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team/{teamId}/stats\n  method: get\n  operationId: GetClientGroupStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - team:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/{teamId}/subteam\n  method: get\n  operationId: GetSubteams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/{teamId}/subteam\n  method: post\n  operationId: CreateSubteam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - team:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team/{teamId}/subteam\n  method: delete\n  operationId: DeleteSubteam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - team:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (35 KB total) ---\n# Full source: https://artifacts.apis.io/bombbomb/agentic-access/bombbomb-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/bombbomb/agentic-access/bombbomb-agentic-access.yml
summary_line: 115 operations · 58 acting · 1 human-in-the-loop
tags:
- Company
- Video Messaging
- Sales
- Marketing
- Human Resources
---
