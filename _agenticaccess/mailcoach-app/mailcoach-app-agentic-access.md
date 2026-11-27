---
acting_count: 47
action_class_counts:
  acting: 47
  connected: 29
api_specs:
- filename: mailcoach-app-automation-mails-api-openapi.yml
  format: yaml
  label: Mailcoach Automation Mails API
  slug: mailcoach-app-automation-mails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-automation-mails-api-openapi.yml
- filename: mailcoach-app-automations-api-openapi.yml
  format: yaml
  label: Mailcoach Automations API
  slug: mailcoach-app-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-automations-api-openapi.yml
- filename: mailcoach-app-campaign-statistics-api-openapi.yml
  format: yaml
  label: Mailcoach Campaign Statistics API
  slug: mailcoach-app-campaign-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-campaign-statistics-api-openapi.yml
- filename: mailcoach-app-campaigns-api-openapi.yml
  format: yaml
  label: Mailcoach Campaigns API
  slug: mailcoach-app-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-campaigns-api-openapi.yml
- filename: mailcoach-app-links-api-openapi.yml
  format: yaml
  label: Mailcoach Links API
  slug: mailcoach-app-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-links-api-openapi.yml
- filename: mailcoach-app-lists-api-openapi.yml
  format: yaml
  label: Mailcoach Lists API
  slug: mailcoach-app-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-lists-api-openapi.yml
- filename: mailcoach-app-segments-api-openapi.yml
  format: yaml
  label: Mailcoach Segments API
  slug: mailcoach-app-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-segments-api-openapi.yml
- filename: mailcoach-app-sends-api-openapi.yml
  format: yaml
  label: Mailcoach Sends API
  slug: mailcoach-app-sends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-sends-api-openapi.yml
- filename: mailcoach-app-subscriber-imports-api-openapi.yml
  format: yaml
  label: Mailcoach Subscriber Imports API
  slug: mailcoach-app-subscriber-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-subscriber-imports-api-openapi.yml
- filename: mailcoach-app-subscribers-api-openapi.yml
  format: yaml
  label: Mailcoach Subscribers API
  slug: mailcoach-app-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-subscribers-api-openapi.yml
- filename: mailcoach-app-suppressions-api-openapi.yml
  format: yaml
  label: Mailcoach Suppressions API
  slug: mailcoach-app-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-suppressions-api-openapi.yml
- filename: mailcoach-app-tags-api-openapi.yml
  format: yaml
  label: Mailcoach Tags API
  slug: mailcoach-app-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-tags-api-openapi.yml
- filename: mailcoach-app-templates-api-openapi.yml
  format: yaml
  label: Mailcoach Templates API
  slug: mailcoach-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-templates-api-openapi.yml
- filename: mailcoach-app-transactional-mails-api-openapi.yml
  format: yaml
  label: Mailcoach Transactional Mails API
  slug: mailcoach-app-transactional-mails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-transactional-mails-api-openapi.yml
- filename: mailcoach-app-uploads-api-openapi.yml
  format: yaml
  label: Mailcoach Uploads API
  slug: mailcoach-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailcoach-app/openapi/mailcoach-app-uploads-api-openapi.yml
consequence_counts:
  physical: 4
  read: 29
  write: 43
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mailcoach Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /campaigns/{campaign}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /campaigns/{campaign}/send-test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /sends/{send}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transactional-mails/send
operation_count: 76
overview: 'Mailcoach exposes 76 API operations that an AI agent could call, of which 47 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 43 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mailcoach
provider_slug: mailcoach-app
slug: mailcoach-app-agentic-access
source_filename: mailcoach-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/mailcoach-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 76\n  by_action_class:\n    acting: 47\n    connected: 29\n  by_consequence:\n    write: 43\n    read: 29\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /uploads\n  method: post\n  operationId: uploadImages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: post\n  operationId: createTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{template}\n  method: get\n  operationId: showTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{template}\n  method: put\n  operationId: updateTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /templates/{template}\n  method: delete\n  operationId: deleteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /suppressions\n  method: get\n  operationId: listSuppressions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suppressions\n  method: post\n  operationId: createSuppression\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /suppressions/{suppression}\n  method: get\n  operationId:\
  \ showSuppression\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suppressions/{suppression}\n  method: delete\n  operationId: deleteSuppression\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists\n  method: get\n  operationId: listEmailLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email-lists\n  method: post\n  operationId: createEmailList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists/{emailList}\n  method: get\n  operationId: showEmailList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email-lists/{emailList}\n  method: put\n  operationId: updateEmailList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists/{emailList}\n  method: delete\n  operationId: deleteEmailList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /email-lists/{emailList}/tags\n  method: get\n  operationId: listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email-lists/{emailList}/tags\n  method: post\n  operationId: createTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists/{emailList}/tags/{tag}\n  method: get\n  operationId: showTag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email-lists/{emailList}/tags/{tag}\n  method: put\n  operationId: updateTag\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists/{emailList}/tags/{tag}\n  method: delete\n  operationId: deleteTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists/{emailList}/segments\n  method: get\n  operationId: listSegments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email-lists/{emailList}/segments\n  method: post\n  operationId: createSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists/{emailList}/segments/{segment}\n  method: get\n  operationId: showSegment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email-lists/{emailList}/segments/{segment}\n  method: put\n  operationId: updateSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists/{emailList}/segments/{segment}\n  method: delete\n  operationId: deleteSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists/{emailList}/subscribers\n  method: get\n  operationId: listSubscribers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email-lists/{emailList}/subscribers\n  method: post\n  operationId: createSubscriber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists/{emailList}/confirm\n  method: post\n  operationId: confirmSubscriberByList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists/{emailList}/unsubscribe\n  method: post\n  operationId: unsubscribeByList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists/{emailList}/resubscribe\n  method: post\n  operationId: resubscribeByList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email-lists/{emailList}/resend-confirmation\n  method: post\n  operationId: resendConfirmationByList\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscribers/{subscriber}\n  method: get\n  operationId: showSubscriber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscribers/{subscriber}\n  method: put\n  operationId: updateSubscriber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscribers/{subscriber}\n  method: delete\n  operationId: deleteSubscriber\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscribers/{subscriber}/confirm\n  method: post\n  operationId: confirmSubscriber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscribers/{subscriber}/unsubscribe\n  method: post\n  operationId: unsubscribeSubscriber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscribers/{subscriber}/resubscribe\n\
  \  method: post\n  operationId: resubscribeSubscriber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscribers/{subscriber}/resend-confirmation\n  method: post\n  operationId: resendConfirmation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscribers/{subscriber}/tags\n  method: post\n  operationId: addSubscriberTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscribers/{subscriber}/tags\n  method: delete\n  operationId: removeSubscriberTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns\n  method: get\n  operationId: listCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: post\n  operationId: createCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /campaigns/{campaign}\n  method: get\n  operationId: showCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign}\n  method: put\n  operationId: updateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign}\n  method: delete\n  operationId: deleteCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign}/send-test\n  method: post\n  operationId:\
  \ sendCampaignTest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign}/send\n  method: post\n  operationId: sendCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign}/pause\n  method: post\n  operationId: pauseCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign}/resume\n  method: post\n  operationId: resumeCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaign}/opens\n  method: get\n  operationId: listCampaignOpens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign}/clicks\n  method: get\n  operationId: listCampaignClicks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign}/unsubscribes\n  method: get\n\
  \  operationId: listCampaignUnsubscribes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaign}/bounces\n  method: get\n  operationId: listCampaignBounces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sends\n  method: get\n  operationId: listSends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sends/{send}\n  method: get\n  operationId: showSend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sends/{send}\n  method: delete\n  operationId: deleteSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/{link}\n  method: get\n  operationId: showLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriber-imports\n  method: get\n  operationId: listSubscriberImports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriber-imports\n  method: post\n  operationId: createSubscriberImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /subscriber-imports/{subscriberImport}\n  method: get\n  operationId: showSubscriberImport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriber-imports/{subscriberImport}\n  method: put\n  operationId: updateSubscriberImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriber-imports/{subscriberImport}\n  method: delete\n  operationId: deleteSubscriberImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /subscriber-imports/{subscriberImport}/append\n  method: post\n  operationId: appendSubscriberImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriber-imports/{subscriberImport}/start\n  method: post\n  operationId: startSubscriberImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactional-mails\n  method: get\n  operationId: listTransactionalMails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /transactional-mails/send\n  method: post\n  operationId: sendTransactionalMail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactional-mails/templates\n  method: get\n  operationId: listTransactionalMailTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactional-mails/templates/{transactionalMailTemplate}\n  method: get\n  operationId: showTransactionalMailTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactional-mails/{transactionalMail}\n\
  \  method: get\n  operationId: showTransactionalMailLogItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactional-mails/{transactionalMail}/resend\n  method: post\n  operationId: resendTransactionalMail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /automation-mails\n  method: get\n  operationId: listAutomationMails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /automation-mails\n  method: post\n  operationId: createAutomationMail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /automation-mails/{automationMail}\n  method: get\n  operationId: showAutomationMail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /automation-mails/{automationMail}\n  method: put\n  operationId: updateAutomationMail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /automation-mails/{automationMail}\n  method: delete\n  operationId: deleteAutomationMail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /automations/{automation}/trigger\n  method: post\n  operationId: triggerAutomation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mailcoach-app/agentic-access/mailcoach-app-agentic-access.yml
summary_line: 76 operations · 47 acting
tags:
- Company
- Email
- Marketing
- GDPR
---
