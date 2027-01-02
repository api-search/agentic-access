---
acting_count: 154
action_class_counts:
  acting: 154
  connected: 81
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
  physical: 14
  read: 81
  safety-critical: 3
  write: 137
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon SES Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopAddressListImportJob
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopArchiveExport
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopArchiveSearch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?Action=GetSendQuota
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?Action=GetSendStatistics
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?Action=SendBounce
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?Action=SendBulkTemplatedEmail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?Action=SendEmail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?Action=SendRawEmail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?Action=SendTemplatedEmail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?Action=UpdateAccountSendingEnabled
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?Action=UpdateConfigurationSetSendingEnabled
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
operation_count: 235
overview: 'Amazon SES exposes 235 API operations that an AI agent could call, of which 154 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 81 read, 137 write, 14 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon SES
provider_slug: amazon-ses
slug: amazon-ses-agentic-access
source_filename: amazon-ses-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/amazon-ses-addon-instance-api-openapi.yml, openapi/amazon-ses-addon-subscription-api-openapi.yml,\n  openapi/amazon-ses-address-list-api-openapi.yml, openapi/amazon-ses-address-list-import-job-api-openapi.yml,\n  openapi/amazon-ses-archive-api-openapi.yml, openapi/amazon-ses-archive-export-api-openapi.yml,\n  openapi/amazon-ses-archive-search-api-openapi.yml, openapi/amazon-ses-configuration-set-tracking-option-api-openapi.yml,\n  openapi/amazon-ses-email-api-openapi.yml, openapi/amazon-ses-identity-policy-api-openapi.yml,\n  openapi/amazon-ses-ingress-point-api-openapi.yml, openapi/amazon-ses-operations-api-openapi.yml,\n  openapi/amazon-ses-receipt-filter-api-openapi.yml, openapi/amazon-ses-receipt-rule-api-openapi.yml,\n  openapi/amazon-ses-receipt-rule-set-api-openapi.yml, openapi/amazon-ses-relay-api-openapi.yml,\n  openapi/amazon-ses-rule-set-api-openapi.yml, openapi/amazon-ses-template-api-openapi.yml,\n  openapi/amazon-ses-traffic-policy-api-openapi.yml\n\
  description: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 235\n  by_action_class:\n    acting: 154\n    connected: 81\n  by_consequence:\n    write: 137\n    read: 81\n    safety-critical: 3\n    physical: 14\n  human_in_the_loop_required: 3\noperations:\n- path: /#CreateAddonInstance\n  method: post\n  operationId: CreateAddonInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetAddonInstance\n  method: post\n  operationId: GetAddonInstance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#DeleteAddonInstance\n  method: post\n  operationId: DeleteAddonInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListAddonInstances\n  method: post\n  operationId: ListAddonInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateAddonSubscription\n  method: post\n  operationId: CreateAddonSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /#GetAddonSubscription\n  method: post\n  operationId: GetAddonSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#DeleteAddonSubscription\n  method: post\n  operationId: DeleteAddonSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListAddonSubscriptions\n  method: post\n  operationId: ListAddonSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateAddressList\n  method: post\n  operationId: CreateAddressList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetAddressList\n  method: post\n  operationId: GetAddressList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#DeleteAddressList\n  method: post\n  operationId: DeleteAddressList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListAddressLists\n  method: post\n  operationId: ListAddressLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /#CreateAddressListImportJob\n  method: post\n  operationId: CreateAddressListImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetAddressListImportJob\n  method: post\n  operationId: GetAddressListImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListAddressListImportJobs\n  method: post\n  operationId: ListAddressListImportJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StartAddressListImportJob\n  method: post\n  operationId: StartAddressListImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StopAddressListImportJob\n  method: post\n  operationId: StopAddressListImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#CreateArchive\n  method: post\n  operationId: CreateArchive\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetArchive\n  method: post\n  operationId: GetArchive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateArchive\n  method: post\n  operationId: UpdateArchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteArchive\n  method: post\n  operationId: DeleteArchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListArchives\n  method: post\n  operationId: ListArchives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetArchiveExport\n  method: post\n  operationId: GetArchiveExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListArchiveExports\n  method: post\n  operationId: ListArchiveExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartArchiveExport\n  method: post\n  operationId: StartArchiveExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StopArchiveExport\n  method: post\n  operationId: StopArchiveExport\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#GetArchiveSearch\n  method: post\n  operationId: GetArchiveSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartArchiveSearch\n  method: post\n  operationId: StartArchiveSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StopArchiveSearch\n  method: post\n  operationId: StopArchiveSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /?Action=CreateConfigurationSetTrackingOptions\n  method: post\n  operationId: CreateConfigurationSetTrackingOptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=DeleteConfigurationSetTrackingOptions\n\
  \  method: post\n  operationId: DeleteConfigurationSetTrackingOptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=UpdateConfigurationSetTrackingOptions\n  method: post\n  operationId: UpdateConfigurationSetTrackingOptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?Action=SendEmail\n  method: post\n  operationId: SendEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/identity/certificates\n  method: post\n  operationId: AssociateEmailIdentityCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/metrics/batch\n  method: post\n  operationId: BatchGetMetricData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets\n  method: post\n  operationId: CreateConfigurationSet\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/contact-lists\n  method: post\n  operationId: CreateContactList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/contact-lists\n  method: get\n  operationId: ListContactLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/custom-verification-email-templates\n  method: post\n  operationId: CreateCustomVerificationEmailTemplate\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/custom-verification-email-templates\n  method: get\n  operationId: ListCustomVerificationEmailTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/dedicated-ip-pools\n  method: post\n  operationId: CreateDedicatedIpPool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/dedicated-ip-pools\n  method: get\n  operationId: ListDedicatedIpPools\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard/test\n  method: post\n  operationId: CreateDeliverabilityTestReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/identities\n  method: post\n  operationId: CreateEmailIdentity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/templates\n  method: post\n  operationId: CreateEmailTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/templates\n  method: get\n  operationId: ListEmailTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/export-jobs\n  method: post\n  operationId: CreateExportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/import-jobs\n  method: post\n  operationId: CreateImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/multi-region-endpoints\n  method: post\n  operationId: CreateMultiRegionEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/multi-region-endpoints\n  method: get\n  operationId: ListMultiRegionEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/tenants\n  method: post\n  operationId: CreateTenant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/tenants/resources\n  method: post\n  operationId: CreateTenantResourceAssociation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets/{ConfigurationSetName}\n  method: delete\n  operationId: DeleteConfigurationSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/configuration-sets/{ConfigurationSetName}\n  method: get\n  operationId: GetConfigurationSet\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/contact-lists/{ContactListName}\n  method: delete\n  operationId: DeleteContactList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/contact-lists/{ContactListName}\n  method: get\n  operationId: GetContactList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/contact-lists/{ContactListName}\n  method: put\n  operationId: UpdateContactList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/custom-verification-email-templates/{TemplateName}\n  method: delete\n  operationId: DeleteCustomVerificationEmailTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/custom-verification-email-templates/{TemplateName}\n  method: get\n  operationId: GetCustomVerificationEmailTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/custom-verification-email-templates/{TemplateName}\n  method: put\n  operationId: UpdateCustomVerificationEmailTemplate\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/dedicated-ip-pools/{PoolName}\n  method: delete\n  operationId: DeleteDedicatedIpPool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/dedicated-ip-pools/{PoolName}\n  method: get\n  operationId: GetDedicatedIpPool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/identities/{EmailIdentity}\n  method: delete\n  operationId: DeleteEmailIdentity\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/identities/{EmailIdentity}\n  method: get\n  operationId: GetEmailIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/templates/{TemplateName}\n  method: delete\n  operationId: DeleteEmailTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/templates/{TemplateName}\n  method: get\n  operationId: GetEmailTemplate\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/templates/{TemplateName}\n  method: put\n  operationId: UpdateEmailTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/multi-region-endpoints/{EndpointName}\n  method: delete\n  operationId: DeleteMultiRegionEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/multi-region-endpoints/{EndpointName}\n  method: get\n  operationId: GetMultiRegionEndpoint\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/suppression/addresses/{EmailAddress}\n  method: delete\n  operationId: DeleteSuppressedDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/suppression/addresses/{EmailAddress}\n  method: get\n  operationId: GetSuppressedDestination\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/tenants/delete\n  method: post\n  operationId: DeleteTenant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/tenants/resources/delete\n  method: post\n  operationId: DeleteTenantResourceAssociation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/identity/certificates/delete\n  method: post\n  operationId: DisassociateEmailIdentityCertificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/account\n  method: get\n  operationId: GetAccount\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard/blacklist-report\n  method: get\n  operationId: GetBlacklistReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/dedicated-ips/{Ip}\n  method: get\n  operationId: GetDedicatedIp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/dedicated-ips\n  method: get\n  operationId: GetDedicatedIps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard\n  method: get\n  operationId: GetDeliverabilityDashboardOptions\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard\n  method: put\n  operationId: PutDeliverabilityDashboardOption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/deliverability-dashboard/test-reports/{ReportId}\n  method: get\n  operationId: GetDeliverabilityTestReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard/campaigns/{CampaignId}\n  method: get\n  operationId: GetDomainDeliverabilityCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard/statistics-report/{Domain}\n  method: get\n  operationId: GetDomainStatisticsReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/email-address-insights\n  method: post\n  operationId: GetEmailAddressInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/export-jobs/{JobId}\n  method: get\n  operationId: GetExportJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/import-jobs/{JobId}\n  method: get\n  operationId: GetImportJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v2/email/insights/{MessageId}\n  method: get\n  operationId: GetMessageInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/reputation/entities/{ReputationEntityType}/{ReputationEntityReference}\n  method: get\n  operationId: GetReputationEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/tenants/get\n  method: post\n  operationId: GetTenant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/list-configuration-sets\n  method: post\n  operationId: ListConfigurationSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/deliverability-dashboard/test-reports\n\
  \  method: get\n  operationId: ListDeliverabilityTestReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/list-identities\n  method: post\n  operationId: ListEmailIdentities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/identity/certificates/list\n  method: post\n  operationId: ListEmailIdentityCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/list-export-jobs\n  method: post\n  operationId: ListExportJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/import-jobs/list\n  method: post\n  operationId: ListImportJobs\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/vdm/recommendations\n  method: post\n  operationId: ListRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/reputation/entities\n  method: post\n  operationId: ListReputationEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/resources/tenants/list\n  method: post\n  operationId: ListResourceTenants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v2/email/suppression/addresses\n  method: get\n  operationId: ListSuppressedDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/suppression/addresses\n  method: put\n  operationId: PutSuppressedDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/tags\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/tags\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/tags\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/email/tenants/resources/list\n  method: post\n  operationId: ListTenantResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/email/tenants/list\n  method: post\n  operationId: ListTenants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# ---\
  \ truncated at 32 KB (74 KB total) ---\n# Full source: https://artifacts.apis.io/amazon-ses/agentic-access/amazon-ses-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/amazon-ses/agentic-access/amazon-ses-agentic-access.yml
summary_line: 235 operations · 154 acting · 3 human-in-the-loop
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
