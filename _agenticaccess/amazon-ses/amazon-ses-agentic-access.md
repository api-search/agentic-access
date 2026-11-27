---
acting_count: 54
action_class_counts:
  acting: 54
  connected: 32
api_specs:
- filename: amazon-ses-email-api-openapi.yml
  format: yaml
  label: Amazon SES Email API
  slug: amazon-ses-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-email-api-openapi.yml
- filename: amazon-ses-addon-instance-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Addon Instance API
  slug: amazon-ses-addon-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-addon-instance-api-openapi.yml
- filename: amazon-ses-addon-subscription-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Addon Subscription API
  slug: amazon-ses-addon-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-addon-subscription-api-openapi.yml
- filename: amazon-ses-address-list-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Address List API
  slug: amazon-ses-address-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-address-list-api-openapi.yml
- filename: amazon-ses-address-list-import-job-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Address List Import Job API
  slug: amazon-ses-address-list-import-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-address-list-import-job-api-openapi.yml
- filename: amazon-ses-archive-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Archive API
  slug: amazon-ses-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-archive-api-openapi.yml
- filename: amazon-ses-archive-export-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Archive Export API
  slug: amazon-ses-archive-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-archive-export-api-openapi.yml
- filename: amazon-ses-archive-search-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Archive Search API
  slug: amazon-ses-archive-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-archive-search-api-openapi.yml
- filename: amazon-ses-configuration-set-tracking-option-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Configuration Set Tracking Option API
  slug: amazon-ses-configuration-set-tracking-option-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-configuration-set-tracking-option-api-openapi.yml
- filename: amazon-ses-identity-policy-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Identity Policy API
  slug: amazon-ses-identity-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-identity-policy-api-openapi.yml
- filename: amazon-ses-ingress-point-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Ingress Point API
  slug: amazon-ses-ingress-point-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-ingress-point-api-openapi.yml
- filename: amazon-ses-operations-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Operations API
  slug: amazon-ses-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-operations-api-openapi.yml
- filename: amazon-ses-receipt-filter-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Receipt Filter API
  slug: amazon-ses-receipt-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-receipt-filter-api-openapi.yml
- filename: amazon-ses-receipt-rule-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Receipt Rule API
  slug: amazon-ses-receipt-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-receipt-rule-api-openapi.yml
- filename: amazon-ses-receipt-rule-set-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Receipt Rule Set API
  slug: amazon-ses-receipt-rule-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-receipt-rule-set-api-openapi.yml
- filename: amazon-ses-relay-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Relay API
  slug: amazon-ses-relay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-relay-api-openapi.yml
- filename: amazon-ses-rule-set-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Rule Set API
  slug: amazon-ses-rule-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-rule-set-api-openapi.yml
- filename: amazon-ses-template-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Template API
  slug: amazon-ses-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-template-api-openapi.yml
- filename: amazon-ses-traffic-policy-api-openapi.yml
  format: yaml
  label: Amazon SES Ses Traffic Policy API
  slug: amazon-ses-traffic-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ses/openapi/amazon-ses-traffic-policy-api-openapi.yml
consequence_counts:
  physical: 5
  read: 32
  write: 49
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon SES Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v2/email/account/sending
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v2/email/configuration-sets/{ConfigurationSetName}/sending
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/email/outbound-bulk-emails
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/email/outbound-custom-verification-emails
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/email/outbound-emails
operation_count: 86
overview: 'Amazon SES exposes 86 API operations that an AI agent could call, of which 54 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 49 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon SES
provider_slug: amazon-ses
slug: amazon-ses-agentic-access
source_filename: amazon-ses-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/amazon-ses-email-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 86\n  by_action_class:\n    acting: 54\n    connected: 32\n  by_consequence:\n    write: 49\n    read: 32\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/email/metrics/batch\n  method: post\n  operationId: BatchGetMetricData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets\n  method: post\n  operationId: CreateConfigurationSet\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets\n  method: get\n  operationId: ListConfigurationSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/configuration-sets/{ConfigurationSetName}/event-destinations\n  method: post\n  operationId: CreateConfigurationSetEventDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets/{ConfigurationSetName}/event-destinations\n\
  \  method: get\n  operationId: GetConfigurationSetEventDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/contact-lists/{ContactListName}/contacts\n  method: post\n  operationId: CreateContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/contact-lists/{ContactListName}/contacts\n  method: get\n  operationId: ListContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/contact-lists\n  method: post\n  operationId: CreateContactList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/contact-lists\n  method: get\n  operationId: ListContactLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/custom-verification-email-templates\n  method: post\n  operationId: CreateCustomVerificationEmailTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/custom-verification-email-templates\n  method: get\n  operationId: ListCustomVerificationEmailTemplates\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/dedicated-ip-pools\n  method: post\n  operationId: CreateDedicatedIpPool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/dedicated-ip-pools\n  method: get\n  operationId: ListDedicatedIpPools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard/test\n  method: post\n  operationId: CreateDeliverabilityTestReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/identities\n  method: post\n  operationId: CreateEmailIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/identities\n  method: get\n  operationId: ListEmailIdentities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/identities/{EmailIdentity}/policies/{PolicyName}\n  method: post\n  operationId: CreateEmailIdentityPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/identities/{EmailIdentity}/policies/{PolicyName}\n  method: delete\n  operationId: DeleteEmailIdentityPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/identities/{EmailIdentity}/policies/{PolicyName}\n  method: put\n  operationId: UpdateEmailIdentityPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/templates\n  method: post\n  operationId: CreateEmailTemplate\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/templates\n  method: get\n  operationId: ListEmailTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/import-jobs\n  method: post\n  operationId: CreateImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/import-jobs\n  method: get\n  operationId: ListImportJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/email/configuration-sets/{ConfigurationSetName}\n  method: delete\n  operationId: DeleteConfigurationSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets/{ConfigurationSetName}\n  method: get\n  operationId: GetConfigurationSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/configuration-sets/{ConfigurationSetName}/event-destinations/{EventDestinationName}\n  method: delete\n  operationId: DeleteConfigurationSetEventDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets/{ConfigurationSetName}/event-destinations/{EventDestinationName}\n  method: put\n  operationId: UpdateConfigurationSetEventDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/contact-lists/{ContactListName}/contacts/{EmailAddress}\n  method: delete\n  operationId: DeleteContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v2/email/contact-lists/{ContactListName}/contacts/{EmailAddress}\n  method: get\n  operationId: GetContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/contact-lists/{ContactListName}/contacts/{EmailAddress}\n  method: put\n  operationId: UpdateContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/contact-lists/{ContactListName}\n  method: delete\n  operationId: DeleteContactList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v2/email/contact-lists/{ContactListName}\n  method: get\n  operationId: GetContactList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/contact-lists/{ContactListName}\n  method: put\n  operationId: UpdateContactList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/custom-verification-email-templates/{TemplateName}\n  method: delete\n  operationId: DeleteCustomVerificationEmailTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/custom-verification-email-templates/{TemplateName}\n  method: get\n  operationId: GetCustomVerificationEmailTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/custom-verification-email-templates/{TemplateName}\n  method: put\n  operationId: UpdateCustomVerificationEmailTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/dedicated-ip-pools/{PoolName}\n  method: delete\n  operationId: DeleteDedicatedIpPool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/dedicated-ip-pools/{PoolName}\n  method: get\n  operationId: GetDedicatedIpPool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/identities/{EmailIdentity}\n  method: delete\n  operationId: DeleteEmailIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/identities/{EmailIdentity}\n  method: get\n  operationId: GetEmailIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /v2/email/templates/{TemplateName}\n  method: delete\n  operationId: DeleteEmailTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/templates/{TemplateName}\n  method: get\n  operationId: GetEmailTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/templates/{TemplateName}\n  method: put\n  operationId: UpdateEmailTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v2/email/suppression/addresses/{EmailAddress}\n  method: delete\n  operationId: DeleteSuppressedDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/suppression/addresses/{EmailAddress}\n  method: get\n  operationId: GetSuppressedDestination\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/account\n  method: get\n  operationId: GetAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard/blacklist-report#BlacklistItemNames\n  method: get\n  operationId: GetBlacklistReports\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/dedicated-ips/{IP}\n  method: get\n  operationId: GetDedicatedIp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/dedicated-ips\n  method: get\n  operationId: GetDedicatedIps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard\n  method: get\n  operationId: GetDeliverabilityDashboardOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard\n  method: put\n  operationId: PutDeliverabilityDashboardOption\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/deliverability-dashboard/test-reports/{ReportId}\n  method: get\n  operationId: GetDeliverabilityTestReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard/campaigns/{CampaignId}\n  method: get\n  operationId: GetDomainDeliverabilityCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard/statistics-report/{Domain}#StartDate&EndDate\n  method: get\n  operationId: GetDomainStatisticsReport\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/identities/{EmailIdentity}/policies\n  method: get\n  operationId: GetEmailIdentityPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/import-jobs/{JobId}\n  method: get\n  operationId: GetImportJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard/test-reports\n  method: get\n  operationId: ListDeliverabilityTestReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard/domains/{SubscribedDomain}/campaigns#StartDate&EndDate\n  method: get\n  operationId: ListDomainDeliverabilityCampaigns\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/vdm/recommendations\n  method: post\n  operationId: ListRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/suppression/addresses\n  method: get\n  operationId: ListSuppressedDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/suppression/addresses\n  method: put\n  operationId: PutSuppressedDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/tags#ResourceArn\n\
  \  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/account/dedicated-ips/warmup\n  method: put\n  operationId: PutAccountDedicatedIpWarmupAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/account/details\n  method: post\n  operationId: PutAccountDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/account/sending\n  method: put\n\
  \  operationId: PutAccountSendingAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/account/suppression\n  method: put\n  operationId: PutAccountSuppressionAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/account/vdm\n  method: put\n  operationId: PutAccountVdmAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets/{ConfigurationSetName}/delivery-options\n  method: put\n  operationId: PutConfigurationSetDeliveryOptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets/{ConfigurationSetName}/reputation-options\n  method: put\n  operationId: PutConfigurationSetReputationOptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets/{ConfigurationSetName}/sending\n\
  \  method: put\n  operationId: PutConfigurationSetSendingOptions\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets/{ConfigurationSetName}/suppression-options\n  method: put\n  operationId: PutConfigurationSetSuppressionOptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets/{ConfigurationSetName}/tracking-options\n  method: put\n  operationId: PutConfigurationSetTrackingOptions\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets/{ConfigurationSetName}/vdm-options\n  method: put\n  operationId: PutConfigurationSetVdmOptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/dedicated-ips/{IP}/pool\n  method: put\n  operationId: PutDedicatedIpInPool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/email/dedicated-ips/{IP}/warmup\n  method: put\n  operationId: PutDedicatedIpWarmupAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/identities/{EmailIdentity}/configuration-set\n  method: put\n  operationId: PutEmailIdentityConfigurationSetAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/identities/{EmailIdentity}/dkim\n  method: put\n  operationId: PutEmailIdentityDkimAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/identities/{EmailIdentity}/dkim/signing\n  method: put\n  operationId: PutEmailIdentityDkimSigningAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/identities/{EmailIdentity}/feedback\n  method: put\n  operationId: PutEmailIdentityFeedbackAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v2/email/identities/{EmailIdentity}/mail-from\n  method: put\n  operationId: PutEmailIdentityMailFromAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/outbound-bulk-emails\n  method: post\n  operationId: SendBulkEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/outbound-custom-verification-emails\n  method: post\n  operationId: SendCustomVerificationEmail\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/outbound-emails\n  method: post\n  operationId: SendEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/tags\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/email/templates/{TemplateName}/render\n  method: post\n  operationId: TestRenderEmailTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/tags#ResourceArn&TagKeys\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-ses/agentic-access/amazon-ses-agentic-access.yml
summary_line: 86 operations · 54 acting
tags:
- Amazon Web Services
- Email
- Email Deliverability
- Email Service
- Marketing Email
- Notification
- SMTP
- Transactional Email
- Bulk Email
- Email Receiving
- DKIM
- Messaging
- Cloud Infrastructure
---
