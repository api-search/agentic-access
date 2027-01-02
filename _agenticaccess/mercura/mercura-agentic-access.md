---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 32
api_specs:
- filename: mercura-accessories-api-openapi.yml
  format: yaml
  label: Mercura Accessories API
  slug: mercura-accessories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-accessories-api-openapi.yml
- filename: mercura-alternatives-api-openapi.yml
  format: yaml
  label: Mercura Alternatives API
  slug: mercura-alternatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-alternatives-api-openapi.yml
- filename: mercura-articles-api-openapi.yml
  format: yaml
  label: Mercura Articles API
  slug: mercura-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-articles-api-openapi.yml
- filename: mercura-contacts-api-openapi.yml
  format: yaml
  label: Mercura Contacts API
  slug: mercura-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-contacts-api-openapi.yml
- filename: mercura-custom-fields-api-openapi.yml
  format: yaml
  label: Mercura Custom Fields API
  slug: mercura-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-custom-fields-api-openapi.yml
- filename: mercura-customer-article-numbers-api-openapi.yml
  format: yaml
  label: Mercura Customer Article Numbers API
  slug: mercura-customer-article-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-customer-article-numbers-api-openapi.yml
- filename: mercura-customers-api-openapi.yml
  format: yaml
  label: Mercura Customers API
  slug: mercura-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-customers-api-openapi.yml
- filename: mercura-jobs-api-openapi.yml
  format: yaml
  label: Mercura Jobs API
  slug: mercura-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-jobs-api-openapi.yml
- filename: mercura-orders-api-openapi.yml
  format: yaml
  label: Mercura Orders API
  slug: mercura-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-orders-api-openapi.yml
- filename: mercura-projects-api-openapi.yml
  format: yaml
  label: Mercura Projects API
  slug: mercura-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-projects-api-openapi.yml
- filename: mercura-statistics-api-openapi.yml
  format: yaml
  label: Mercura Statistics API
  slug: mercura-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-statistics-api-openapi.yml
- filename: mercura-successors-api-openapi.yml
  format: yaml
  label: Mercura Successors API
  slug: mercura-successors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-successors-api-openapi.yml
- filename: mercura-supplier-requests-api-openapi.yml
  format: yaml
  label: Mercura Supplier Requests API
  slug: mercura-supplier-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-supplier-requests-api-openapi.yml
- filename: mercura-suppliers-api-openapi.yml
  format: yaml
  label: Mercura Suppliers API
  slug: mercura-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-suppliers-api-openapi.yml
- filename: mercura-tenders-api-openapi.yml
  format: yaml
  label: Mercura Tenders API
  slug: mercura-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-tenders-api-openapi.yml
- filename: mercura-unit-conversions-api-openapi.yml
  format: yaml
  label: Mercura Unit Conversions API
  slug: mercura-unit-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-unit-conversions-api-openapi.yml
- filename: mercura-uploads-api-openapi.yml
  format: yaml
  label: Mercura Uploads API
  slug: mercura-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-uploads-api-openapi.yml
- filename: mercura-users-api-openapi.yml
  format: yaml
  label: Mercura Users API
  slug: mercura-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-users-api-openapi.yml
- filename: mercura-webhooks-api-openapi.yml
  format: yaml
  label: Mercura Webhooks API
  slug: mercura-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercura/openapi/mercura-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 32
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mercura Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{order_id}/acknowledgements
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{order_id}/events
operation_count: 53
overview: 'Mercura exposes 53 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 18 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mercura
provider_slug: mercura
slug: mercura-agentic-access
source_filename: mercura-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/mercura-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 53\n  by_action_class:\n    acting: 21\n    connected: 32\n  by_consequence:\n    write: 18\n    read: 32\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /tenders\n  method: post\n  operationId: public_tenders_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tenders\n  method: get\n  operationId: public_tenders_list\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenders/documents\n  method: get\n  operationId: public_tenders_document_feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenders/{tender_id}\n  method: get\n  operationId: public_tenders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenders/{tender_id}\n  method: patch\n  operationId: public_tenders_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tenders/{tender_id}/documents\n  method: get\n  operationId:\
  \ public_tenders_list_documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenders/{tender_id}/file\n  method: get\n  operationId: public_tenders_get_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenders/{tender_id}/acknowledgements\n  method: post\n  operationId: public_tenders_acknowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tenders/{tender_id}/events\n  method: post\n  operationId: public_tenders_record_event\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: post\n  operationId: public_orders_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: get\n  operationId: public_orders_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{order_id}\n  method: get\n  operationId: public_orders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /orders/{order_id}/file\n  method: get\n  operationId: public_orders_get_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{order_id}/acknowledgements\n  method: post\n  operationId: public_orders_acknowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{order_id}/events\n  method: post\n  operationId: public_orders_record_event\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /supplier-requests\n  method: get\n  operationId: public_supplier_requests_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /supplier-requests/{supplier_request_id}\n  method: get\n  operationId: public_supplier_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: public_projects_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}\n  method: get\n  operationId: public_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /projects/{project_id}\n  method: patch\n  operationId: public_projects_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/acknowledgements\n  method: post\n  operationId: public_projects_acknowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/accessories\n  method: post\n  operationId: public_accessories_bulk_upsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/accessories\n  method: get\n  operationId: public_accessories_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/alternatives\n  method: post\n  operationId: public_alternatives_bulk_upsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/alternatives\n  method: get\n  operationId: public_alternatives_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/successors\n\
  \  method: post\n  operationId: public_successors_bulk_upsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/successors\n  method: get\n  operationId: public_successors_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/unit-conversions\n  method: post\n  operationId: public_unit_conversions_bulk_upsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/unit-conversions\n  method: get\n\
  \  operationId: public_unit_conversions_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/customer-article-numbers\n  method: post\n  operationId: public_customer_article_numbers_bulk_upsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles/customer-article-numbers\n  method: get\n  operationId: public_customer_article_numbers_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles\n  method: post\n  operationId: public_articles_bulk_upsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /articles\n  method: get\n  operationId: public_articles_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{article_number}\n  method: get\n  operationId: public_articles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers\n  method: post\n  operationId: public_customers_bulk_upsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /customers\n  method: get\n  operationId: public_customers_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customer_id}\n  method: get\n  operationId: public_customers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suppliers\n  method: post\n  operationId: public_suppliers_bulk_upsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /suppliers\n  method: get\n  operationId: public_suppliers_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /suppliers/{supplier_id}\n  method: get\n  operationId: public_suppliers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: post\n  operationId: public_contacts_bulk_upsert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts\n  method: get\n  operationId: public_contacts_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{contact_id}\n  method: get\n  operationId: public_contacts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{contact_id}\n  method: patch\n  operationId: public_contacts_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{contact_id}\n  method: delete\n  operationId: public_contacts_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom-fields\n  method: get\n  operationId: public_custom_fields_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: public_users_list_by_email\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{user_id}\n  method: get\n  operationId: public_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{job_id}\n  method: get\n  operationId: public_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /uploads\n  method: post\n  operationId: public_uploads_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /uploads/{upload_id}\n  method: get\n  operationId: public_uploads_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /statistics/selections\n  method: get\n  operationId: public_statistics_selections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document-links\n  method: get\n  operationId: public_document_links_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mercura/agentic-access/mercura-agentic-access.yml
summary_line: 53 operations · 21 acting
tags:
- Quote Automation
- Order Processing
- Inside Sales
- ERP Integration
- Technical Wholesale
- Distributor
- Manufacturer
---
