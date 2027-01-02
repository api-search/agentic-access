---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 10
api_specs:
- filename: immowelt-getexportstatus-api-openapi.yml
  format: yaml
  label: Immowelt Get Export Status API
  slug: immowelt-getexportstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-getexportstatus-api-openapi.yml
- filename: immowelt-health-api-openapi.yml
  format: yaml
  label: Immowelt Health API
  slug: immowelt-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-health-api-openapi.yml
- filename: immowelt-lead-api-openapi.yml
  format: yaml
  label: Immowelt Lead API
  slug: immowelt-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-lead-api-openapi.yml
- filename: immowelt-leads-api-openapi.yml
  format: yaml
  label: Immowelt Leads API
  slug: immowelt-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-leads-api-openapi.yml
- filename: immowelt-listing-api-openapi.yml
  format: yaml
  label: Immowelt Listing API
  slug: immowelt-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-listing-api-openapi.yml
- filename: immowelt-media-api-openapi.yml
  format: yaml
  label: Immowelt Media API
  slug: immowelt-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-media-api-openapi.yml
- filename: immowelt-project-api-openapi.yml
  format: yaml
  label: Immowelt Project API
  slug: immowelt-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-project-api-openapi.yml
- filename: immowelt-requestlistingsexport-api-openapi.yml
  format: yaml
  label: Immowelt Request Listings Export API
  slug: immowelt-requestlistingsexport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-requestlistingsexport-api-openapi.yml
- filename: immowelt-webhook-api-openapi.yml
  format: yaml
  label: Immowelt Webhook API
  slug: immowelt-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-webhook-api-openapi.yml
consequence_counts:
  read: 10
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Immowelt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'Immowelt exposes 25 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Immowelt
provider_slug: immowelt
slug: immowelt-agentic-access
source_filename: immowelt-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/immowelt-getexportstatus-api-openapi.yml, openapi/immowelt-health-api-openapi.yml,\n  openapi/immowelt-lead-api-openapi.yml, openapi/immowelt-leads-api-openapi.yml, openapi/immowelt-listing-api-openapi.yml,\n  openapi/immowelt-media-api-openapi.yml, openapi/immowelt-project-api-openapi.yml, openapi/immowelt-requestlistingsexport-api-openapi.yml,\n  openapi/immowelt-webhook-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 10\n    acting: 15\n  by_consequence:\n    read: 10\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /get-export-status/{exportRequestId}\n  method: get\n  operationId: getExportStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: healthcheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leads\n  method: post\n  operationId: createLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /leads\n  method: post\n  operationId: createLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /leads\n  method: get\n  operationId: getLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leads/{leadId}\n  method: get\n  operationId: getLeadById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings\n  method: post\n  operationId: createListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listings\n  method: get\n  operationId: getListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/{externalListingId}\n\
  \  method: get\n  operationId: getListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /listings/{externalListingId}\n  method: put\n  operationId: updateListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /listings/{externalListingId}\n  method: delete\n  operationId: deleteListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /medias\n  method: post\n  operationId: requestPresignedUrlMedia\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: get\n  operationId: getProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{externalProjectId}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /projects/{externalProjectId}\n  method: put\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{externalProjectId}\n  method: delete\n  operationId: deleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{externalProjectId}/assign\n  method: post\n  operationId: assignListingsToProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{externalProjectId}/unassign\n  method: post\n  operationId: unassignListingsFromProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /request-listings-export\n  method: post\n  operationId: requestListingsExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook/subscriptions\n  method: post\n  operationId: createSubscription\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook/subscriptions\n  method: get\n  operationId: getAllSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook/subscriptions/{id}\n  method: put\n  operationId: updateSubscriptionById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook/subscriptions/{id}\n  method: delete\n  operationId: deleteSubscriptionById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook/subscriptions/{id}/audit\n  method: get\n  operationId: subscriptionAuditById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/immowelt/agentic-access/immowelt-agentic-access.yml
summary_line: 25 operations · 15 acting
tags:
- Real Estate
- Marketplace
- Germany
- Austria
- Property Listings
---
