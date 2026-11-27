---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 43
api_specs:
- filename: calendly-webhook-api-asyncapi.yml
  format: yaml
  label: Calendly Webhook API
  slug: webhook-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/calendly/asyncapi/calendly-webhook-api-asyncapi.yml
- filename: calendly-availability-api-openapi.yml
  format: yaml
  label: Calendly Availability API
  slug: calendly-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-availability-api-openapi.yml
- filename: calendly-groups-api-openapi.yml
  format: yaml
  label: Calendly Groups API
  slug: calendly-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-groups-api-openapi.yml
- filename: calendly-organizations-api-openapi.yml
  format: yaml
  label: Calendly Organizations API
  slug: calendly-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-organizations-api-openapi.yml
- filename: calendly-shares-api-openapi.yml
  format: yaml
  label: Calendly Shares API
  slug: calendly-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-shares-api-openapi.yml
- filename: calendly-users-api-openapi.yml
  format: yaml
  label: Calendly Users API
  slug: calendly-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-users-api-openapi.yml
- filename: calendly-activitylog-api-openapi.yml
  format: yaml
  label: Calendly Activity Log API
  slug: calendly-activitylog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-activitylog-api-openapi.yml
- filename: calendly-contacts-api-openapi.yml
  format: yaml
  label: Calendly Contacts API
  slug: calendly-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-contacts-api-openapi.yml
- filename: calendly-datacompliance-api-openapi.yml
  format: yaml
  label: Calendly Data Compliance API
  slug: calendly-datacompliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-datacompliance-api-openapi.yml
- filename: calendly-eventtypes-api-openapi.yml
  format: yaml
  label: Calendly Event Types API
  slug: calendly-eventtypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-eventtypes-api-openapi.yml
- filename: calendly-locations-api-openapi.yml
  format: yaml
  label: Calendly Locations API
  slug: calendly-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-locations-api-openapi.yml
- filename: calendly-notetaker-api-openapi.yml
  format: yaml
  label: Calendly Notetaker API
  slug: calendly-notetaker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-notetaker-api-openapi.yml
- filename: calendly-outgoingcommunications-api-openapi.yml
  format: yaml
  label: Calendly Outgoing Communications API
  slug: calendly-outgoingcommunications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-outgoingcommunications-api-openapi.yml
- filename: calendly-routingforms-api-openapi.yml
  format: yaml
  label: Calendly Routing Forms API
  slug: calendly-routingforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-routingforms-api-openapi.yml
- filename: calendly-scheduledevents-api-openapi.yml
  format: yaml
  label: Calendly Scheduled Events API
  slug: calendly-scheduledevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-scheduledevents-api-openapi.yml
- filename: calendly-webhooks-api-openapi.yml
  format: yaml
  label: Calendly Webhooks API
  slug: calendly-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-webhooks-api-openapi.yml
- filename: calendly-scheduling-links-api-openapi.yml
  format: yaml
  label: Calendly Scheduling Links API
  slug: calendly-scheduling-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-scheduling-links-api-openapi.yml
consequence_counts:
  read: 43
  safety-critical: 1
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Calendly Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /organizations/{org_uuid}/invitations/{uuid}
operation_count: 65
overview: 'Calendly exposes 65 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 43 read, 21 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Calendly
provider_slug: calendly
slug: calendly-agentic-access
source_filename: calendly-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/calendly-activitylog-api-openapi.yml, openapi/calendly-availability-api-openapi.yml,\n  openapi/calendly-contacts-api-openapi.yml, openapi/calendly-datacompliance-api-openapi.yml,\n  openapi/calendly-eventtypes-api-openapi.yml, openapi/calendly-groups-api-openapi.yml, openapi/calendly-locations-api-openapi.yml,\n  openapi/calendly-notetaker-api-openapi.yml, openapi/calendly-organizations-api-openapi.yml,\n  openapi/calendly-outgoingcommunications-api-openapi.yml, openapi/calendly-routingforms-api-openapi.yml,\n  openapi/calendly-scheduledevents-api-openapi.yml, openapi/calendly-scheduling-links-api-openapi.yml,\n  openapi/calendly-shares-api-openapi.yml, openapi/calendly-users-api-openapi.yml, openapi/calendly-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and\
  \ bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 65\n  by_action_class:\n    connected: 43\n    acting: 22\n  by_consequence:\n    read: 43\n    write: 21\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /activity_log_entries\n  method: get\n  operationId: activityLog_list-activity-log-entries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user_availability_schedules/{uuid}\n  method: get\n  operationId: availability_get-user-availability-schedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /event_type_availability_schedules\n  method: get\n  operationId: availability_get-event-type-availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /event_type_availability_schedules\n  method: patch\n  operationId: availability_update-event-type-availability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user_availability_schedules\n  method: get\n  operationId: availability_list-user-availability-schedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user_busy_times\n  method: get\n  operationId: availability_list-user-busy-times\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: post\n  operationId: contacts_create-contact\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts\n  method: get\n  operationId: contacts_list-contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{uuid}\n  method: delete\n  operationId: contacts_delete-contacts-uuid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{uuid}\n  method: get\n  operationId: contacts_get-contact\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{uuid}\n  method: patch\n  operationId: contacts_patch-contacts-uuid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/custom_field_definitions/{uuid}\n  method: get\n  operationId: contacts_get-contact-custom-field-definition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/custom_field_definitions\n  method: get\n  operationId: contacts_list-contact-custom-field-definitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data_compliance/deletion/invitees\n\
  \  method: post\n  operationId: dataCompliance_delete-invitee-data\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data_compliance/deletion/events\n  method: post\n  operationId: dataCompliance_delete-scheduled-event-data\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /event_types\n  method: post\n  operationId: eventTypes_create-event-type\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /event_types\n  method: get\n  operationId: eventTypes_list-event-types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /one_off_event_types\n  method: post\n  operationId: eventTypes_create-one-off-event-type\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /event_types/{uuid}\n  method: get\n  operationId: eventTypes_get-event-type\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /event_types/{uuid}\n  method: patch\n  operationId: eventTypes_update-event-type\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /event_type_available_times\n  method: get\n  operationId: eventTypes_list-event-type-available-times\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /event_type_memberships\n  method: get\n  operationId: eventTypes_list-event-type-memberships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{uuid}\n  method: get\n  operationId: groups_get-group\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /group_relationships/{uuid}\n  method: get\n  operationId: groups_get-group-relationship\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /group_relationships\n  method: get\n  operationId: groups_list-group-relationships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups\n  method: get\n  operationId: groups_list-groups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /locations\n  method: get\n  operationId: locations_list-user-locations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meeting_recaps/{uuid}\n  method: delete\n  operationId: notetaker_delete-meeting-recaps-uuid\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meeting_recaps/{uuid}\n  method: get\n  operationId: notetaker_get-meeting-recaps-uuid-recap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meeting_recaps/{uuid}\n  method: patch\n  operationId: notetaker_update-meeting-recaps-uuid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meeting_recaps/{uuid}/transcript\n  method: get\n  operationId: notetaker_get-transcript-meeting-recaps\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meeting_recaps\n  method: get\n  operationId: notetaker_list-meeting-recaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{uuid}\n  method: get\n  operationId: organizations_get-organization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{org_uuid}/invitations/{uuid}\n  method: get\n  operationId: organizations_get-organization-invitation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{org_uuid}/invitations/{uuid}\n  method: delete\n  operationId: organizations_revoke-organization-invitation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /organization_memberships/{uuid}\n  method: get\n  operationId: organizations_get-organization-membership\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization_memberships/{uuid}\n  method: delete\n  operationId: organizations_delete-organization-membership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{team_uuid}\n\
  \  method: get\n  operationId: organizations_get-team\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{uuid}/invitations\n  method: post\n  operationId: organizations_create-organization-invitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{uuid}/invitations\n  method: get\n  operationId: organizations_list-organization-invitations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization_memberships\n  method: get\n  operationId: organizations_list-organization-memberships\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams\n  method: get\n  operationId: organizations_list-teams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outgoing_communications\n  method: get\n  operationId: outgoingCommunications_list-outgoing-communications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routing_forms/{uuid}\n  method: get\n  operationId: routingForms_get-routing-form\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routing_form_submissions/{uuid}\n  method: get\n  operationId: routingForms_get-routing-form-submission\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routing_form_submissions\n  method: get\n  operationId: routingForms_list-routing-form-submissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routing_forms\n  method: get\n  operationId: routingForms_list-routing-forms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduled_events/{uuid}/cancellation\n  method: post\n  operationId: scheduledEvents_create-scheduled-event-cancellation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invitees\n  method:\
  \ post\n  operationId: scheduledEvents_create-event-invitee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invitee_no_shows\n  method: post\n  operationId: scheduledEvents_create-invitee-no-show\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invitee_no_shows/{uuid}\n  method: delete\n  operationId: scheduledEvents_delete-invitee-no-show\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invitee_no_shows/{uuid}\n  method: get\n  operationId: scheduledEvents_get-invitee-no-show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduled_events/{uuid}\n  method: get\n  operationId: scheduledEvents_get-scheduled-event\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduled_events/{event_uuid}/invitees/{invitee_uuid}\n  method: get\n  operationId: scheduledEvents_get-event-invitee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduled_events/{uuid}/invitees\n  method: get\n  operationId: scheduledEvents_list-event-invitees\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduled_events\n  method: get\n  operationId: scheduledEvents_list-scheduled-events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduling_links\n  method: post\n  operationId: schedulingLinks_create-scheduling-link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shares\n  method: post\n  operationId: shares_create-share\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me\n  method: get\n  operationId: users_get-current-user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{uuid}\n  method: get\n  operationId: users_get-user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook_subscriptions\n  method: post\n  operationId: webhooks_create-webhook-subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook_subscriptions\n  method: get\n  operationId: webhooks_list-webhook-subscriptions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook_subscriptions/{webhook_uuid}\n  method: delete\n  operationId: webhooks_delete-webhook-subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook_subscriptions/{webhook_uuid}\n  method: get\n  operationId: webhooks_get-webhook-subscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sample_webhook_data\n  method: get\n  operationId: webhooks_get-sample-webhook-data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n"
source_yaml_url: https://artifacts.apis.io/calendly/agentic-access/calendly-agentic-access.yml
summary_line: 65 operations · 22 acting · 1 human-in-the-loop
tags:
- Appointments
- Automation
- Booking
- Calendar
- Meetings
- Scheduling
---
