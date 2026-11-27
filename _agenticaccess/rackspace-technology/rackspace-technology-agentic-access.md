---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 51
api_specs:
- filename: rackspace-technology-contacts-api-openapi.yml
  format: yaml
  label: Rackspace Technology Contacts API
  slug: rackspace-technology-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-contacts-api-openapi.yml
- filename: rackspace-technology-currency-api-openapi.yml
  format: yaml
  label: Rackspace Technology Currency API
  slug: rackspace-technology-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-currency-api-openapi.yml
- filename: rackspace-technology-domains-api-openapi.yml
  format: yaml
  label: Rackspace Technology Domains API
  slug: rackspace-technology-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-domains-api-openapi.yml
- filename: rackspace-technology-limits-api-openapi.yml
  format: yaml
  label: Rackspace Technology Limits API
  slug: rackspace-technology-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-limits-api-openapi.yml
- filename: rackspace-technology-metadata-api-openapi.yml
  format: yaml
  label: Rackspace Technology Metadata API
  slug: rackspace-technology-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-metadata-api-openapi.yml
- filename: rackspace-technology-multifactor-api-openapi.yml
  format: yaml
  label: Rackspace Technology MultiFactor API
  slug: rackspace-technology-multifactor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-multifactor-api-openapi.yml
- filename: rackspace-technology-offerings-api-openapi.yml
  format: yaml
  label: Rackspace Technology Offerings API
  slug: rackspace-technology-offerings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-offerings-api-openapi.yml
- filename: rackspace-technology-phonepin-api-openapi.yml
  format: yaml
  label: Rackspace Technology PhonePin API
  slug: rackspace-technology-phonepin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-phonepin-api-openapi.yml
- filename: rackspace-technology-pricing-api-openapi.yml
  format: yaml
  label: Rackspace Technology Pricing API
  slug: rackspace-technology-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-pricing-api-openapi.yml
- filename: rackspace-technology-products-api-openapi.yml
  format: yaml
  label: Rackspace Technology Products API
  slug: rackspace-technology-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-products-api-openapi.yml
- filename: rackspace-technology-records-api-openapi.yml
  format: yaml
  label: Rackspace Technology Records API
  slug: rackspace-technology-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-records-api-openapi.yml
- filename: rackspace-technology-roles-api-openapi.yml
  format: yaml
  label: Rackspace Technology Roles API
  slug: rackspace-technology-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-roles-api-openapi.yml
- filename: rackspace-technology-secretqa-api-openapi.yml
  format: yaml
  label: Rackspace Technology SecretQA API
  slug: rackspace-technology-secretqa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-secretqa-api-openapi.yml
- filename: rackspace-technology-tenants-api-openapi.yml
  format: yaml
  label: Rackspace Technology Tenants API
  slug: rackspace-technology-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-tenants-api-openapi.yml
- filename: rackspace-technology-tokens-api-openapi.yml
  format: yaml
  label: Rackspace Technology Tokens API
  slug: rackspace-technology-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-tokens-api-openapi.yml
- filename: rackspace-technology-users-api-openapi.yml
  format: yaml
  label: Rackspace Technology Users API
  slug: rackspace-technology-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-users-api-openapi.yml
- filename: rackspace-technology-versions-api-openapi.yml
  format: yaml
  label: Rackspace Technology Versions API
  slug: rackspace-technology-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-versions-api-openapi.yml
- filename: rackspace-technology-customer-accounts-api-openapi.yml
  format: yaml
  label: Rackspace Technology Customer Accounts API
  slug: rackspace-technology-customer-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-customer-accounts-api-openapi.yml
- filename: rackspace-technology-reverse-dns-api-openapi.yml
  format: yaml
  label: Rackspace Technology Reverse DNS API
  slug: rackspace-technology-reverse-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rackspace-technology/openapi/rackspace-technology-reverse-dns-api-openapi.yml
consequence_counts:
  read: 51
  safety-critical: 2
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Rackspace Technology Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2.0/tokens/{tokenId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2.0/users/{userId}/OS-KSADM/credentials/RAX-KSKEY:apiKeyCredentials
operation_count: 77
overview: 'Rackspace Technology exposes 77 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 51 read, 24 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rackspace Technology
provider_slug: rackspace-technology
slug: rackspace-technology-agentic-access
source_filename: rackspace-technology-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/rackspace-technology-contacts-api-openapi.yml, openapi/rackspace-technology-currency-api-openapi.yml,\n  openapi/rackspace-technology-customer-accounts-api-openapi.yml, openapi/rackspace-technology-domains-api-openapi.yml,\n  openapi/rackspace-technology-limits-api-openapi.yml, openapi/rackspace-technology-metadata-api-openapi.yml,\n  openapi/rackspace-technology-multifactor-api-openapi.yml, openapi/rackspace-technology-offerings-api-openapi.yml,\n  openapi/rackspace-technology-phonepin-api-openapi.yml, openapi/rackspace-technology-pricing-api-openapi.yml,\n  openapi/rackspace-technology-products-api-openapi.yml, openapi/rackspace-technology-records-api-openapi.yml,\n  openapi/rackspace-technology-reverse-dns-api-openapi.yml, openapi/rackspace-technology-roles-api-openapi.yml,\n  openapi/rackspace-technology-secretqa-api-openapi.yml, openapi/rackspace-technology-tenants-api-openapi.yml,\n  openapi/rackspace-technology-tokens-api-openapi.yml,\
  \ openapi/rackspace-technology-users-api-openapi.yml,\n  openapi/rackspace-technology-versions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 77\n  by_action_class:\n    connected: 51\n    acting: 26\n  by_consequence:\n    read: 51\n    write: 24\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/customer_accounts/{rcn}/contacts\n  method: get\n  operationId: getListOfContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer_accounts/{rcn}/contacts/{contactId}\n  method: get\n  operationId: getContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/currencies/{currencyCode}\n  method: get\n  operationId: getCurrency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer_accounts\n  method: get\n  operationId: getListOfCustomerAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer_accounts/{rcn}\n  method: get\n  operationId: getCustomerAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer_accounts/{rcn}/status_history\n  method: get\n  operationId: getListOfCustomerAccountStatusHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/customer_accounts/{rcn}/history\n  method: get\n  operationId: getListOfCustomerAccountHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers/{customerId}/history\n  method: get\n  operationId: getListOfCustomerHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account}/domains\n  method: get\n  operationId: listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account}/domains\n  method: post\n  operationId: createDomains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{account}/domains\n  method: put\n  operationId: updateDomains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{account}/domains\n  method: delete\n  operationId: deleteDomains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{account}/domains/search\n  method: get\n  operationId: searchDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /{account}/domains/import\n  method: post\n  operationId: importDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{account}/domains/{domainId}\n  method: get\n  operationId: showDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account}/domains/{domainId}\n  method: put\n  operationId: updateDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{account}/domains/{domainId}\n\
  \  method: delete\n  operationId: deleteDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{account}/domains/{domainId}/changes\n  method: get\n  operationId: showDomainChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account}/domains/{domainId}/export\n  method: get\n  operationId: exportDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account}/domains/{domainId}/clone\n  method: post\n  operationId: cloneDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{account}/domains/{domainId}/subdomains\n  method: get\n  operationId: listSubdomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/RAX-AUTH/domains\n  method: get\n  operationId: getV20RAXAUTHDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/RAX-AUTH/domains/{domainId}\n  method: get\n  operationId: getDomainById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account}/limits\n  method: get\n  operationId: listLimits\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account}/limits/types\n  method: get\n  operationId: listLimitTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account}/limits/{type}\n  method: get\n  operationId: showLimit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{resourceType}/{resourceId}/metadata\n  method: get\n  operationId: getListOfAllMetadataForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{resourceType}/{resourceId}/metadata/{key}\n  method: get\n  operationId: getSpecificMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{resourceType}/{resourceId}/metadata/{key}/details\n  method: get\n  operationId: getDetailsForSpecificMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users/{userId}/RAX-AUTH/multi-factor\n  method: put\n  operationId: updateMultiFactorSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.0/users/{userId}/RAX-AUTH/multi-factor/mobile-phones\n  method: post\n  operationId: addMobilePhone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/offerings\n  method: get\n  operationId: getOfferings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users/{userId}/RAX-AUTH/phone-pin\n  method: get\n  operationId: getPhonePin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users/{userId}/RAX-AUTH/phone-pin\n  method: put\n  operationId: updatePhonePin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/commitGrids\n  method: get\n  operationId: getCommitGrids\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/commitGrids/{gridId}\n  method: get\n  operationId: getCommitGrid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/volumeGrids\n  method: get\n  operationId: getVolumeGrids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/volumeGrids/{gridId}\n  method: get\n  operationId: getVolumeGrid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/calculate/discount\n  method: post\n  operationId: calculateDiscount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v2/products\n  method: get\n  operationId: getProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/products/{productCode}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account}/domains/{domainId}/records\n  method: get\n  operationId: listRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account}/domains/{domainId}/records\n  method: post\n  operationId: addRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /{account}/domains/{domainId}/records\n  method: delete\n  operationId: deleteRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{account}/domains/{domainId}/records/{recordId}\n  method: get\n  operationId: showRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account}/domains/{domainId}/records/{recordId}\n  method: delete\n  operationId: deleteRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /{account}/rdns\n  method: post\n  operationId: addPtrRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{account}/rdns/{serviceName}\n  method: get\n  operationId: listPtrRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account}/rdns/{serviceName}\n  method: delete\n  operationId: deletePtrRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /{account}/rdns/{serviceName}/{recordId}\n  method: get\n  operationId: showPtrRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users/{userId}/roles\n  method: get\n  operationId: listGlobalRolesAssignedToUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users/{userId}/RAX-AUTH/effective-roles\n  method: get\n  operationId: listEffectiveRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users/{userId}/roles/OS-KSADM/{roleId}\n  method: put\n  operationId: addRoleToUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.0/users/{userId}/roles/OS-KSADM/{roleId}\n  method: delete\n  operationId: deleteGlobalRoleFromUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.0/OS-KSADM/roles\n  method: get\n  operationId: listRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/OS-KSADM/roles/{roleId}\n  method: get\n  operationId: getRoleById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users/{userId}/RAX-KSQA/secretqa\n  method:\
  \ get\n  operationId: getSecretQa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users/{userId}/RAX-KSQA/secretqa\n  method: put\n  operationId: updateSecretQa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.0/tenants\n  method: get\n  operationId: listTenants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/tenants/{tenantId}\n  method: get\n  operationId: getTenantById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/tokens\n\
  \  method: post\n  operationId: authenticate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.0/tokens/{tokenId}\n  method: get\n  operationId: validateToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/tokens/{tokenId}\n  method: delete\n  operationId: revokeToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2.0/tokens/{tokenId}/endpoints\n  method: get\n  operationId:\
  \ listEndpointsForToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users\n  method: post\n  operationId: addUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.0/users/{userId}\n  method: get\n  operationId: getUserById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users/{userId}\n  method: post\n  operationId: updateUser\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.0/users/{userId}\n  method: delete\n  operationId: deleteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.0/users/{userId}/RAX-AUTH/domains\n  method: get\n  operationId: getAccessibleDomainsForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users/{userId}/OS-KSADM/credentials\n  method: get\n  operationId: listUserCredentials\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users/{userId}/OS-KSADM/credentials\n  method: post\n  operationId: addUserCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.0/users/{userId}/OS-KSADM/credentials/RAX-KSKEY:apiKeyCredentials\n  method: get\n  operationId: getUserApiKeyCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0/users/{userId}/OS-KSADM/credentials/RAX-KSKEY:apiKeyCredentials\n  method: post\n  operationId: resetApiKeyForUser\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2.0/users/{userId}/OS-KSADM/credentials/RAX-KSKEY:apiKeyCredentials\n  method: delete\n  operationId: deleteUserApiKeyCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: listVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.0\n  method: get\n  operationId: showVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rackspace-technology/agentic-access/rackspace-technology-agentic-access.yml
summary_line: 77 operations · 26 acting · 2 human-in-the-loop
tags:
- Cloud
- Managed Service
- Multi-Cloud
- Infrastructure
- DevOps
---
