---
acting_count: 90
action_class_counts:
  acting: 90
  connected: 83
api_specs:
- filename: telerivet-com-airtimetransaction-api-openapi.yml
  format: yaml
  label: Telerivet Airtime Transaction API
  slug: telerivet-com-airtimetransaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-airtimetransaction-api-openapi.yml
- filename: telerivet-com-campaign-api-openapi.yml
  format: yaml
  label: Telerivet Campaign API
  slug: telerivet-com-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-campaign-api-openapi.yml
- filename: telerivet-com-contact-api-openapi.yml
  format: yaml
  label: Telerivet Contact API
  slug: telerivet-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-contact-api-openapi.yml
- filename: telerivet-com-dashboard-api-openapi.yml
  format: yaml
  label: Telerivet Dashboard API
  slug: telerivet-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-dashboard-api-openapi.yml
- filename: telerivet-com-datatable-api-openapi.yml
  format: yaml
  label: Telerivet Data Table API
  slug: telerivet-com-datatable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-datatable-api-openapi.yml
- filename: telerivet-com-group-api-openapi.yml
  format: yaml
  label: Telerivet Group API
  slug: telerivet-com-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-group-api-openapi.yml
- filename: telerivet-com-label-api-openapi.yml
  format: yaml
  label: Telerivet Label API
  slug: telerivet-com-label-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-label-api-openapi.yml
- filename: telerivet-com-message-api-openapi.yml
  format: yaml
  label: Telerivet Message API
  slug: telerivet-com-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-message-api-openapi.yml
- filename: telerivet-com-messagetemplate-api-openapi.yml
  format: yaml
  label: Telerivet Message Template API
  slug: telerivet-com-messagetemplate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-messagetemplate-api-openapi.yml
- filename: telerivet-com-organization-api-openapi.yml
  format: yaml
  label: Telerivet Organization API
  slug: telerivet-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-organization-api-openapi.yml
- filename: telerivet-com-phone-api-openapi.yml
  format: yaml
  label: Telerivet Phone API
  slug: telerivet-com-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-phone-api-openapi.yml
- filename: telerivet-com-project-api-openapi.yml
  format: yaml
  label: Telerivet Project API
  slug: telerivet-com-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-project-api-openapi.yml
- filename: telerivet-com-scheduledmessage-api-openapi.yml
  format: yaml
  label: Telerivet Scheduled Message API
  slug: telerivet-com-scheduledmessage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-scheduledmessage-api-openapi.yml
- filename: telerivet-com-service-api-openapi.yml
  format: yaml
  label: Telerivet Service API
  slug: telerivet-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-service-api-openapi.yml
- filename: telerivet-com-solution-api-openapi.yml
  format: yaml
  label: Telerivet Solution API
  slug: telerivet-com-solution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-solution-api-openapi.yml
- filename: telerivet-com-storedfile-api-openapi.yml
  format: yaml
  label: Telerivet Stored File API
  slug: telerivet-com-storedfile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-storedfile-api-openapi.yml
- filename: telerivet-com-task-api-openapi.yml
  format: yaml
  label: Telerivet Task API
  slug: telerivet-com-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-task-api-openapi.yml
- filename: telerivet-com-webhook-api-openapi.yml
  format: yaml
  label: Telerivet Webhook API
  slug: telerivet-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-webhook-api-openapi.yml
- filename: telerivet-com-webhooks-api-openapi.yml
  format: yaml
  label: Telerivet Webhooks API
  slug: telerivet-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 8
  read: 83
  safety-critical: 2
  write: 80
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Telerivet Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{project_id}/phones/{id}/reset_sent_message_count
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/projects/{project_id}/services/{id}/states/{contact_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{project_id}/broadcasts/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{project_id}/campaigns/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{project_id}/messages/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{project_id}/messages/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{project_id}/messages/{id}/send_read_receipt
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{project_id}/messages/{id}/send_typing_indicator
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{project_id}/send_broadcast
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{project_id}/send_multi
operation_count: 173
overview: 'Telerivet exposes 173 API operations that an AI agent could call, of which 90 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 83 read, 80 write, 8 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Telerivet
provider_slug: telerivet-com
slug: telerivet-com-agentic-access
source_filename: telerivet-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/telerivet-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 173\n  by_action_class:\n    connected: 83\n    acting: 90\n  by_consequence:\n    read: 83\n    write: 80\n    physical: 8\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/organizations\n  method: get\n  operationId: API_queryOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}\n  method: get\n  operationId: API_getOrganizationById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}\n  method: post\n  operationId: Organization_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/billing\n  method: get\n  operationId: Organization_getBillingDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/billing_transaction_totals\n  method: get\n  operationId: Organization_getBillingTransactionTotals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/billing_transactions\n\
  \  method: get\n  operationId: Organization_queryBillingTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/message_stats\n  method: get\n  operationId: Organization_getMessageStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/projects\n  method: post\n  operationId: Organization_createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organizations/{organization_id}/projects\n  method: get\n  operationId: Organization_queryProjects\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/usage/{usage_type}\n  method: get\n  operationId: Organization_getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{organization_id}/usage_history\n  method: get\n  operationId: Organization_getUsageHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: get\n  operationId: API_queryProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}\n  method: get\n  operationId: API_getProjectById\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}\n  method: post\n  operationId: Project_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/airtime_stats\n  method: get\n  operationId: Project_getAirtimeStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/airtime_transactions\n  method: get\n  operationId: Project_queryAirtimeTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/airtime_transactions/{id}\n\
  \  method: get\n  operationId: Project_getAirtimeTransactionById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/broadcasts\n  method: get\n  operationId: Project_queryBroadcasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/broadcasts/{id}\n  method: get\n  operationId: Project_getBroadcastById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/broadcasts/{id}/cancel\n  method: post\n  operationId: Broadcast_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/campaigns\n  method: get\n  operationId: Project_queryCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/campaigns\n  method: post\n  operationId: Project_createCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/campaigns/{id}\n  method: post\n  operationId: Campaign_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/campaigns/{id}\n  method: delete\n  operationId: Campaign_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/campaigns/{id}\n  method: get\n  operationId: Project_getCampaignById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/campaigns/{id}/send\n  method: post\n  operationId: Campaign_send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/campaigns/{id}/unschedule\n  method: post\n  operationId: Campaign_unschedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/contact_fields\n  method: get\n  operationId: Project_getContactFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/contact_fields\n  method: post\n  operationId: Project_updateContactFields\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/contact_stats\n  method: get\n  operationId: Project_getContactStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/contacts\n  method: post\n  operationId: Project_getOrCreateContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/contacts\n  method: get\n  operationId: Project_queryContacts\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/contacts/{id}\n  method: post\n  operationId: Contact_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/contacts/{id}\n  method: delete\n  operationId: Contact_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/contacts/{id}\n  method: get\n  operationId: Project_getContactById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/contacts/{id}/groups\n  method: get\n  operationId: Contact_queryGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/contacts/{id}/messages\n  method: get\n  operationId: Contact_queryMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/contacts/{id}/rows\n  method: get\n  operationId: Contact_queryDataRows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/contacts/{id}/scheduled\n  method: get\n  operationId: Contact_queryScheduledMessages\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/contacts/{id}/states\n  method: get\n  operationId: Contact_queryServiceStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/create_group\n  method: post\n  operationId: Project_createGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/create_table\n  method: post\n  operationId: Project_createDataTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/dashboards\n  method: get\n  operationId: Project_queryDashboards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/dashboards\n  method: post\n  operationId: Project_createDashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/dashboards/{id}\n  method: get\n  operationId: Project_getDashboardById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/projects/{project_id}/dashboards/{id}\n  method: post\n  operationId: Dashboard_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/dashboards/{id}\n  method: delete\n  operationId: Dashboard_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/dashboards/{id}/cards\n  method: get\n  operationId: Dashboard_queryCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/projects/{project_id}/dashboards/{id}/cards\n  method: post\n  operationId: Dashboard_createCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/dashboards/{id}/cards/{card_id}\n  method: get\n  operationId: Dashboard_getCardById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/dashboards/{dashboard_id}/cards/{id}\n  method: post\n  operationId: DashboardCard_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/dashboards/{dashboard_id}/cards/{id}\n  method: delete\n  operationId: DashboardCard_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/data_table_stats\n  method: get\n  operationId: Project_getDataTableStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/files\n  method: get\n  operationId: Project_queryFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/files\n  method:\
  \ post\n  operationId: Project_uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/files/{id}\n  method: get\n  operationId: Project_getFileById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/files/{id}\n  method: post\n  operationId: StoredFile_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/files/{id}\n  method: delete\n \
  \ operationId: StoredFile_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/groups\n  method: get\n  operationId: Project_queryGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/groups\n  method: post\n  operationId: Project_getOrCreateGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/groups/{id}\n  method: get\n  operationId:\
  \ Project_getGroupById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/groups/{id}\n  method: post\n  operationId: Group_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/groups/{id}\n  method: delete\n  operationId: Group_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/groups/{id}/contacts\n  method: get\n  operationId: Group_queryContacts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/groups/{group_id}/contacts/{contact_id}\n  method: put\n  operationId: Contact_addToGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/groups/{group_id}/contacts/{contact_id}\n  method: delete\n  operationId: Contact_removeFromGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/groups/{id}/scheduled\n\
  \  method: get\n  operationId: Group_queryScheduledMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/import_contacts\n  method: post\n  operationId: Project_importContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/labels\n  method: get\n  operationId: Project_queryLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/labels\n  method: post\n  operationId: Project_getOrCreateLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/labels/{id}\n  method: get\n  operationId: Project_getLabelById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/labels/{id}\n  method: post\n  operationId: Label_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/labels/{id}\n  method: delete\n  operationId: Label_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/labels/{id}/messages\n  method: get\n  operationId: Label_queryMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/labels/{label_id}/messages/{message_id}\n  method: put\n  operationId: Message_addLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/labels/{label_id}/messages/{message_id}\n  method: delete\n  operationId: Message_removeLabel\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/message_fields\n  method: get\n  operationId: Project_getMessageFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/message_fields\n  method: post\n  operationId: Project_updateMessageFields\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/message_stats\n  method: get\n  operationId: Project_getMessageStats\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/message_templates\n  method: get\n  operationId: Project_queryMessageTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/message_templates\n  method: post\n  operationId: Project_createMessageTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/message_templates/{id}\n  method: get\n  operationId: Project_getMessageTemplateById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/message_templates/{id}\n  method: post\n  operationId: MessageTemplate_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/message_templates/{id}\n  method: delete\n  operationId: MessageTemplate_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/messages\n  method: get\n  operationId: Project_queryMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/messages/receive\n  method: post\n  operationId: Project_receiveMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/messages/send\n  method: post\n  operationId: Project_sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/messages/{id}\n  method: post\n  operationId: Message_save\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/messages/{id}\n  method: delete\n  operationId: Message_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/messages/{id}\n  method: get\n  operationId: Project_getMessageById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/messages/{id}/cancel\n  method: post\n  operationId: Message_cancel\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/messages/{id}/resend\n  method: post\n  operationId: Message_resend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/messages/{id}/send_read_receipt\n  method: post\n  operationId: Message_sendReadReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/messages/{id}/send_typing_indicator\n  method: post\n  operationId: Message_sendTypingIndicator\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/phones\n  method: get\n  operationId: Project_queryPhones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/phones\n  method: post\n  operationId: Project_createPhone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/phones/{id}\n  method: get\n  operationId: Project_getPhoneById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/phones/{id}\n  method: post\n  operationId: Phone_save\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/phones/{id}/app_logs\n  method: get\n  operationId: Phone_queryAppLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/phones/{id}/messages\n  method: get\n  operationId: Phone_queryMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/phones/{id}/reset_sent_message_count\n  method: post\n  operationId: Phone_resetSentMessageCount\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/projects/{project_id}/phones/{id}/status_history\n  method: get\n  operationId: Phone_getStatusHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/relative_scheduled\n  method: post\n  operationId: Project_createRelativeScheduledMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/relative_scheduled\n  method: get\n  operationId: Project_queryRelativeScheduledMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (52 KB total) ---\n# Full source: https://artifacts.apis.io/telerivet-com/agentic-access/telerivet-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/telerivet-com/agentic-access/telerivet-com-agentic-access.yml
summary_line: 173 operations · 90 acting · 2 human-in-the-loop
tags:
- Messaging
- Communications
- Mobile
- Platform
---
