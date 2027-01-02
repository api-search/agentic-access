---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 24
api_specs:
- filename: oracle-siebel-event-pubsub-asyncapi.yml
  format: yaml
  label: Oracle Siebel Event Pub/Sub API
  slug: oracle-siebel-event-pubsub-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/oracle-siebel/asyncapi/oracle-siebel-event-pubsub-asyncapi.yml
- filename: oracle-siebel-accounts-api-openapi.yml
  format: yaml
  label: Oracle Siebel Accounts API
  slug: oracle-siebel-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-siebel/openapi/oracle-siebel-accounts-api-openapi.yml
- filename: oracle-siebel-activities-api-openapi.yml
  format: yaml
  label: Oracle Siebel Activities API
  slug: oracle-siebel-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-siebel/openapi/oracle-siebel-activities-api-openapi.yml
- filename: oracle-siebel-business-services-api-openapi.yml
  format: yaml
  label: Oracle Siebel Business Services API
  slug: oracle-siebel-business-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-siebel/openapi/oracle-siebel-business-services-api-openapi.yml
- filename: oracle-siebel-contacts-api-openapi.yml
  format: yaml
  label: Oracle Siebel Contacts API
  slug: oracle-siebel-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-siebel/openapi/oracle-siebel-contacts-api-openapi.yml
- filename: oracle-siebel-metadata-api-openapi.yml
  format: yaml
  label: Oracle Siebel Metadata API
  slug: oracle-siebel-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-siebel/openapi/oracle-siebel-metadata-api-openapi.yml
- filename: oracle-siebel-opportunities-api-openapi.yml
  format: yaml
  label: Oracle Siebel Opportunities API
  slug: oracle-siebel-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-siebel/openapi/oracle-siebel-opportunities-api-openapi.yml
- filename: oracle-siebel-orders-api-openapi.yml
  format: yaml
  label: Oracle Siebel Orders API
  slug: oracle-siebel-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-siebel/openapi/oracle-siebel-orders-api-openapi.yml
- filename: oracle-siebel-products-api-openapi.yml
  format: yaml
  label: Oracle Siebel Products API
  slug: oracle-siebel-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-siebel/openapi/oracle-siebel-products-api-openapi.yml
- filename: oracle-siebel-repository-api-openapi.yml
  format: yaml
  label: Oracle Siebel Repository API
  slug: oracle-siebel-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-siebel/openapi/oracle-siebel-repository-api-openapi.yml
- filename: oracle-siebel-service-requests-api-openapi.yml
  format: yaml
  label: Oracle Siebel Service Requests API
  slug: oracle-siebel-service-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-siebel/openapi/oracle-siebel-service-requests-api-openapi.yml
consequence_counts:
  read: 24
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Oracle Siebel Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 42
overview: 'Oracle Siebel exposes 42 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 18 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Oracle Siebel
provider_slug: oracle-siebel
slug: oracle-siebel-agentic-access
source_filename: oracle-siebel-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/oracle-siebel-accounts-api-openapi.yml, openapi/oracle-siebel-activities-api-openapi.yml,\n  openapi/oracle-siebel-business-services-api-openapi.yml, openapi/oracle-siebel-contacts-api-openapi.yml,\n  openapi/oracle-siebel-metadata-api-openapi.yml, openapi/oracle-siebel-opportunities-api-openapi.yml,\n  openapi/oracle-siebel-orders-api-openapi.yml, openapi/oracle-siebel-products-api-openapi.yml,\n  openapi/oracle-siebel-repository-api-openapi.yml, openapi/oracle-siebel-service-requests-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 24\n    acting: 18\n  by_consequence:\n    read: 24\n    write: 18\n  human_in_the_loop_required:\
  \ 0\noperations:\n- path: /data/Account/Account\n  method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Account/Account\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/Account/Account/{AccountId}\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Account/Account/{AccountId}\n  method: put\n  operationId: upsertAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/Account/Account/{AccountId}\n  method: delete\n  operationId: deleteAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/Account/Account/{AccountId}/Contact\n  method: get\n  operationId: listAccountContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Account/Account/{AccountId}/Contact\n  method: put\n  operationId: upsertAccountContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/Account/Account/{AccountId}/Opportunity\n  method: get\n  operationId: listAccountOpportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Activity/Activity\n  method: get\n  operationId: listActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Activity/Activity\n  method: post\n  operationId: createActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /data/Activity/Activity/{ActivityId}\n  method: get\n  operationId: getActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Activity/Activity/{ActivityId}\n  method: put\n  operationId: upsertActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/Activity/Activity/{ActivityId}\n  method: delete\n  operationId: deleteActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /service/{ServiceName}/{MethodName}\n  method: post\n  operationId: invokeBusinessService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /service/describe\n  method: get\n  operationId: describeBusinessServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /service/{ServiceName}/describe\n  method: get\n  operationId: describeBusinessService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Account/Account/{AccountId}/Contact\n  method: get\n  operationId: listAccountContacts\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Account/Account/{AccountId}/Contact\n  method: put\n  operationId: upsertAccountContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/Contact/Contact\n  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Contact/Contact\n  method: post\n  operationId: createContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /data/Contact/Contact/{ContactId}\n  method: get\n  operationId: getContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Contact/Contact/{ContactId}\n  method: put\n  operationId: upsertContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/Contact/Contact/{ContactId}\n  method: delete\n  operationId: deleteContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /service/describe\n  method: get\n  operationId: describeBusinessServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /service/{ServiceName}/describe\n  method: get\n  operationId: describeBusinessService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{WorkspaceName}/describe\n  method: get\n  operationId: describeWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/{BusinessObject}/{BusinessComponent}/describe\n  method: get\n  operationId: describeBusinessComponent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /data/Account/Account/{AccountId}/Opportunity\n  method: get\n  operationId: listAccountOpportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Opportunity/Opportunity\n  method: get\n  operationId: listOpportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Opportunity/Opportunity\n  method: post\n  operationId: createOpportunity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/Opportunity/Opportunity/{OpportunityId}\n  method: get\n  operationId: getOpportunity\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Opportunity/Opportunity/{OpportunityId}\n  method: put\n  operationId: upsertOpportunity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/Opportunity/Opportunity/{OpportunityId}\n  method: delete\n  operationId: deleteOpportunity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/Order Entry/Order Entry - Orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Product/Product\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{WorkspaceName}/describe\n  method: get\n  operationId: describeWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/{WorkspaceName}/{RepositoryObject}/{ObjectName}\n  method: get\n  operationId: getRepositoryObject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Service Request/Service Request\n  method: get\n  operationId: listServiceRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Service Request/Service Request\n  method: post\n  operationId: createServiceRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/Service Request/Service Request/{ServiceRequestId}\n  method: get\n  operationId: getServiceRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/Service Request/Service Request/{ServiceRequestId}\n  method: put\n  operationId: upsertServiceRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/Service Request/Service Request/{ServiceRequestId}\n  method: delete\n  operationId: deleteServiceRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/oracle-siebel/agentic-access/oracle-siebel-agentic-access.yml
summary_line: 42 operations · 18 acting
tags:
- CRM
- Customer Management
- Enterprise Software
- Marketing Automation
- Oracle
- Sales Automation
- Service Automation
- Real-Time
---
