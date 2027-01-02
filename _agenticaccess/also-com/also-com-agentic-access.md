---
acting_count: 51
action_class_counts:
  acting: 51
  connected: 24
api_specs:
- filename: also-com-authenticate-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Authenticate API
  slug: also-com-authenticate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-authenticate-api-openapi.yml
- filename: also-com-company-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Company API
  slug: also-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-company-api-openapi.yml
- filename: also-com-credit-check-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Credit check API
  slug: also-com-credit-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-credit-check-api-openapi.yml
- filename: also-com-departments-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Departments API
  slug: also-com-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-departments-api-openapi.yml
- filename: also-com-marketplace-price-management-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Marketplace price management API
  slug: also-com-marketplace-price-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-marketplace-price-management-api-openapi.yml
- filename: also-com-marketplace-services-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Marketplace services API
  slug: also-com-marketplace-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-marketplace-services-api-openapi.yml
- filename: also-com-marketplaces-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Marketplaces API
  slug: also-com-marketplaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-marketplaces-api-openapi.yml
- filename: also-com-renew-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Renew API
  slug: also-com-renew-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-renew-api-openapi.yml
- filename: also-com-reports-and-invoices-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Reports and Invoices API
  slug: also-com-reports-and-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-reports-and-invoices-api-openapi.yml
- filename: also-com-reseller-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Reseller API
  slug: also-com-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-reseller-api-openapi.yml
- filename: also-com-security-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Security API
  slug: also-com-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-security-api-openapi.yml
- filename: also-com-special-deal-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Special Deal API
  slug: also-com-special-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-special-deal-api-openapi.yml
- filename: also-com-subscription-actions-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Subscription actions API
  slug: also-com-subscription-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-subscription-actions-api-openapi.yml
- filename: also-com-subscription-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Subscription API
  slug: also-com-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-subscription-api-openapi.yml
- filename: also-com-subscription-management-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Subscription management API
  slug: also-com-subscription-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-subscription-management-api-openapi.yml
- filename: also-com-terminate-account-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Terminate account API
  slug: also-com-terminate-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-terminate-account-api-openapi.yml
- filename: also-com-upgrade-api-openapi.yml
  format: yaml
  label: ALSO Holding AG Upgrade API
  slug: also-com-upgrade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-upgrade-api-openapi.yml
- filename: also-com-user-api-openapi.yml
  format: yaml
  label: ALSO Holding AG User API
  slug: also-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/also-com/openapi/also-com-user-api-openapi.yml
consequence_counts:
  physical: 10
  read: 24
  safety-critical: 3
  write: 38
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: ALSO Holding AG Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /ResetDefaultRenewValues
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /TerminateAccount
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /TerminateSessionToken
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ApproveCreditCheckOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /DeclineCreditCheckOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /DeleteSpecialDeal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ExecuteReport
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /GetLatestInvoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /GetPreviewInvoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /GetReports
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /RetryLastFailedProvisioning
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /SetSpecialDeal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /UpdateMarketplaceServiceCharges
operation_count: 75
overview: 'ALSO Holding AG exposes 75 API operations that an AI agent could call, of which 51 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 38 write, 10 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ALSO Holding AG
provider_slug: also-com
slug: also-com-agentic-access
source_filename: also-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/also-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 75\n  by_action_class:\n    acting: 51\n    connected: 24\n  by_consequence:\n    write: 38\n    safety-critical: 3\n    read: 24\n    physical: 10\n  human_in_the_loop_required: 3\noperations:\n- path: /GetSessionToken\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /BeginSessionAuthentication\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /CompleteSessionAuthentication\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /TerminateSessionToken\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /PingPong\n  method: post\n  operationId: pingpong\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /CreateReseller\n  method: post\n  operationId: CreateReseller\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /UpdateReseller\n  method: post\n  operationId: updateReseller\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /CreateCompany\n  method: post\n  operationId: CreateCompany\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /UpdateCompany\n  method: post\n  operationId: updatecompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetSubscription\n  method: post\n  operationId: getsubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetSubscriptions\n\
  \  method: post\n  operationId: getsubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetSubscriptionWithAddons\n  method: post\n  operationId: getsubscriptionwithaddons\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetSubscriptionDependencies\n  method: post\n  operationId: getsubscriptiondependencies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetPossibleServicesForParent\n  method: post\n  operationId: GetPossibleServicesForParent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetFieldsForService\n  method: post\n  operationId: GetFieldsForService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ValidateFields\n  method: post\n  operationId: ValidateFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetRemoteEnums\n  method: post\n  operationId: GetRemoteEnums\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /CreateSubscription\n\
  \  method: post\n  operationId: CreateSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /UpdateSubscription\n  method: post\n  operationId: updatesubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /SetCreditLimit\n  method: post\n  operationId: SetCreditLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /GetCreditLimit\n  method: post\n  operationId: GetCreditLimit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ListCreditCheckOrdersForApproval\n  method: post\n  operationId: ListCreditCheckOrdersForApproval\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ApproveCreditCheckOrder\n  method: post\n  operationId: ApproveCreditCheckOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /DeclineCreditCheckOrder\n  method: post\n  operationId: DeclineCreditCheckOrder\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetAccountCustomActionsWithFields\n  method: post\n  operationId: GetAccountCustomActionsWithFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetRemoteEnumValuesForCustomAction\n  method: post\n  operationId: GetRemoteEnumValuesForCustomAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ExecuteAccountCustomAction\n  method: post\n  operationId: ExecuteAccountCustomAction\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetUser\n  method: post\n  operationId: getuser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetUsers\n  method: post\n  operationId: getusers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /CreateUser\n  method: post\n  operationId: createuser\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /TerminateAccount\n  method: post\n  operationId: terminateaccount\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /GetReports\n  method: post\n  operationId: getreports\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /ExecuteReport\n  method: post\n  operationId: executereport\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetMarketplaces\n  method: post\n  operationId: getMarketplaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetAvailableServicesForMarketplace\n  method: post\n  operationId: GetAvailableServicesForMarketplace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /AddMarketplaceServices\n  method: post\n  operationId: AddMarketplaceServices\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /DeleteMarketplaceServices\n  method: post\n  operationId: DeleteMarketplaceServices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /DeleteMarketplaceService\n  method: post\n  operationId: DeleteMarketplaceService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /GetMarketplaceServiceCharges\n  method: post\n  operationId: getMarketplaceServiceCharges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /UpdateMarketplaceServiceCharges\n  method: post\n  operationId: updateMarketplaceServiceCharges\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /CreateMarketplace\n  method: post\n  operationId: CreateMarketplace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /DeleteMarketplace\n  method: post\n  operationId: DeleteMarketplaces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetSpecialProductTermsForService\n  method: post\n  operationId: GetSpecialProductTermsForService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /AcceptTermsForMarketplaceService\n  method: post\n  operationId: AcceptTermsForMarketplaceService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /ListMarketplaceServices\n  method: post\n  operationId: ListMarketplaceServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /UpdateMarketplaceServices\n  method: post\n  operationId: UpdateMarketplaceServices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetReseller\n  method: post\n  operationId: getReseller\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetResellers\n  method: post\n  operationId: GetResellers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetCompany\n  method: post\n  operationId: getcompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetCompanies\n  method: post\n  operationId: GetCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /CreateDepartment\n  method: post\n  operationId: CreateDepartment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /UpdateDepartment\n  method: post\n\
  \  operationId: UpdateDepartment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetDepartment\n  method: post\n  operationId: GetDepartment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetDepartments\n  method: post\n  operationId: GetDepartments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetResellerByVatId\n  method: post\n  operationId: getResellerByVatId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetCompanyByVatId\n\
  \  method: post\n  operationId: getcompanyByVatId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetLatestInvoices\n  method: post\n  operationId: getlatestinvoices\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetInvoiceAggregationReport\n  method: post\n  operationId: getInvoiceAggregationReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetAllProductAccountsWithFieldsReport\n\
  \  method: post\n  operationId: getAllProductAccountsWithFieldsReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetLatestInvoicesForPeriod\n  method: post\n  operationId: getLatestInvoicesForPeriod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /GetSecurityRoles\n  method: post\n  operationId: GetSecurityRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /UpdateSecurityRolesUsers\n  method: post\n  operationId: UpdateSecurityRolesUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /RetryLastFailedProvisioning\n  method: post\n  operationId: RetryLastFailedProvisioning\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetPreviewInvoices\n  method: post\n  operationId: getpreviewinvoices\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /UpdateUser\n  method: post\n  operationId: updateuser\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetServiceInformation\n  method: post\n  operationId: getserviceinformation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetPossibleServicesForUpgrade\n  method: post\n  operationId: getpossibleproductsforupgrade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetSubscriptionFieldsForUpgrade\n\
  \  method: post\n  operationId: getpossiblefieldsforupgrade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ExecuteSubscriptionUpgrade\n  method: post\n  operationId: executeproductupgrade\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /GetSubscriptionFieldsForRenew\n  method: post\n  operationId: getpossiblefieldsforrenew\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ConfigureSubscriptionRenew\n  method: post\n  operationId: executeproductrenew\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ResetDefaultRenewValues\n  method: post\n  operationId: resetdefaultrenewvalues\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /GetSpecialDeal\n  method: post\n  operationId: GetSpecialDeal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /SetSpecialDeal\n  method: post\n  operationId: SetSpecialDeal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /DeleteSpecialDeal\n  method: post\n  operationId: DeleteSpecialDeal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/also-com/agentic-access/also-com-agentic-access.yml
summary_line: 75 operations · 51 acting · 3 human-in-the-loop
tags:
- Company
- IT Distribution
- Cloud Marketplace
- Technology Provider
- B2B
- Reseller
- IoT
- Cybersecurity
---
