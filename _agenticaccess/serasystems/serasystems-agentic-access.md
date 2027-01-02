---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 47
api_specs:
- filename: serasystems-appointments-api-openapi.yml
  format: yaml
  label: Sera Systems Appointments API
  slug: serasystems-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-appointments-api-openapi.yml
- filename: serasystems-availability-api-openapi.yml
  format: yaml
  label: Sera Systems Availability API
  slug: serasystems-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-availability-api-openapi.yml
- filename: serasystems-calls-api-openapi.yml
  format: yaml
  label: Sera Systems Calls API
  slug: serasystems-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-calls-api-openapi.yml
- filename: serasystems-crew-members-api-openapi.yml
  format: yaml
  label: Sera Systems Crew members API
  slug: serasystems-crew-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-crew-members-api-openapi.yml
- filename: serasystems-customers-api-openapi.yml
  format: yaml
  label: Sera Systems Customers API
  slug: serasystems-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-customers-api-openapi.yml
- filename: serasystems-deletions-api-openapi.yml
  format: yaml
  label: Sera Systems Deletions API
  slug: serasystems-deletions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-deletions-api-openapi.yml
- filename: serasystems-departments-api-openapi.yml
  format: yaml
  label: Sera Systems Departments API
  slug: serasystems-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-departments-api-openapi.yml
- filename: serasystems-invoices-api-openapi.yml
  format: yaml
  label: Sera Systems Invoices API
  slug: serasystems-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-invoices-api-openapi.yml
- filename: serasystems-jobs-api-openapi.yml
  format: yaml
  label: Sera Systems Jobs API
  slug: serasystems-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-jobs-api-openapi.yml
- filename: serasystems-leads-api-openapi.yml
  format: yaml
  label: Sera Systems Leads API
  slug: serasystems-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-leads-api-openapi.yml
- filename: serasystems-membership-benefits-api-openapi.yml
  format: yaml
  label: Sera Systems Membership benefits API
  slug: serasystems-membership-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-membership-benefits-api-openapi.yml
- filename: serasystems-membership-plans-api-openapi.yml
  format: yaml
  label: Sera Systems Membership plans API
  slug: serasystems-membership-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-membership-plans-api-openapi.yml
- filename: serasystems-memberships-api-openapi.yml
  format: yaml
  label: Sera Systems Memberships API
  slug: serasystems-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-memberships-api-openapi.yml
- filename: serasystems-opportunities-api-openapi.yml
  format: yaml
  label: Sera Systems Opportunities API
  slug: serasystems-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-opportunities-api-openapi.yml
- filename: serasystems-payments-api-openapi.yml
  format: yaml
  label: Sera Systems Payments API
  slug: serasystems-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-payments-api-openapi.yml
- filename: serasystems-quotes-api-openapi.yml
  format: yaml
  label: Sera Systems Quotes API
  slug: serasystems-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-quotes-api-openapi.yml
- filename: serasystems-service-categories-api-openapi.yml
  format: yaml
  label: Sera Systems Service categories API
  slug: serasystems-service-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-service-categories-api-openapi.yml
- filename: serasystems-tasks-api-openapi.yml
  format: yaml
  label: Sera Systems Tasks API
  slug: serasystems-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-tasks-api-openapi.yml
- filename: serasystems-technicians-api-openapi.yml
  format: yaml
  label: Sera Systems Technicians API
  slug: serasystems-technicians-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-technicians-api-openapi.yml
- filename: serasystems-warranty-plans-api-openapi.yml
  format: yaml
  label: Sera Systems Warranty plans API
  slug: serasystems-warranty-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-warranty-plans-api-openapi.yml
consequence_counts:
  physical: 1
  read: 47
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sera Systems Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments
operation_count: 76
overview: 'Sera Systems exposes 76 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 47 read, 28 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sera Systems
provider_slug: serasystems
slug: serasystems-agentic-access
source_filename: serasystems-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/serasystems-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 76\n  by_action_class:\n    connected: 47\n    acting: 29\n  by_consequence:\n    read: 47\n    write: 28\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/customers\n  method: get\n  operationId: listCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers\n  method: post\n  operationId: createCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers/{customer_id}\n  method: get\n  operationId: getCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers/{customer_id}\n  method: patch\n  operationId: updateCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers/{customer_id}/tags\n  method: post\n  operationId: addCustomerTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers/{customer_id}/tags\n  method: put\n  operationId: replaceCustomerTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers/{customer_id}/tags/{customer_tag_id}\n  method: delete\n  operationId: removeCustomerTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/addresses\n  method: get\n  operationId: listAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/addresses/{address_id}\n  method: get\n  operationId: getAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer_tags\n  method: get\n  operationId: listCustomerTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customer_tags/{customer_tag_id}\n  method: get\n  operationId: getCustomerTag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/hold\n  method: post\n  operationId: holdJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}/resume\n  method: post\n  operationId: resumeJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}/close\n  method: post\n  operationId: closeJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}/cancel\n  method: post\n  operationId: cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}/reopen\n  method: post\n  operationId: reopenJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/opportunities\n  method: get\n  operationId: listOpportunities\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/opportunities/{opportunity_id}\n  method: get\n  operationId: getOpportunity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/appointments\n  method: get\n  operationId: listAppointments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/appointments\n  method: post\n  operationId: createAppointment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointments/{appointment_id}\n  method: get\n  operationId: getAppointment\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/appointments/{appointment_id}\n  method: patch\n  operationId: updateAppointment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointments/{appointment_id}/cancel\n  method: post\n  operationId: cancelAppointment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointments/{appointment_id}/crew_members\n  method: post\n  operationId: addAppointmentCrewMembers\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointments/{appointment_id}/crew_members/{crew_member_id}\n  method: delete\n  operationId: removeAppointmentCrewMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices/{invoice_id}\n  method: get\n  operationId: getInvoice\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments\n  method: get\n  operationId: listPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments\n  method: post\n  operationId: createPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payments/{payment_id}\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes\n  method: get\n  operationId:\
  \ listQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes\n  method: post\n  operationId: createQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quotes/{quote_id}\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes/{quote_id}\n  method: patch\n  operationId: updateQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quotes/{quote_id}/line_items\n  method: put\n  operationId: replaceQuoteLineItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quotes/{quote_id}/accept\n  method: post\n  operationId: acceptQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quotes/{quote_id}/propose\n  method: post\n  operationId: proposeQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quotes/{quote_id}/decline\n  method: post\n  operationId: declineQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quotes/{quote_id}/draft\n  method: post\n  operationId: draftQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memberships\n  method: get\n  operationId: listMemberships\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memberships/{membership_id}\n  method: get\n  operationId: getMembership\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/membership_benefits\n  method: get\n  operationId: listMembershipBenefits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/membership_benefits/{membership_benefit_id}\n  method: get\n  operationId: getMembershipBenefit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/membership_benefit_uses\n  method: get\n  operationId: listMembershipBenefitUses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/membership_benefit_uses/{membership_benefit_use_id}\n  method: get\n  operationId: getMembershipBenefitUse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/membership_plans\n  method: get\n  operationId: listMembershipPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/membership_plans/{membership_plan_id}\n  method: get\n  operationId: getMembershipPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls\n  method: get\n  operationId: listCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/calls/{call_id}\n  method: get\n  operationId: getCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads\n  method: get\n  operationId: listLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads\n  method: post\n  operationId: createLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/leads/{lead_id}\n  method: get\n  operationId: getLead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads/{lead_id}\n  method:\
  \ patch\n  operationId: updateLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/leads/{lead_id}/close\n  method: post\n  operationId: closeLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/leads/{lead_id}/reopen\n  method: post\n  operationId: reopenLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/service_categories\n  method: get\n  operationId: listServiceCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/service_categories/{service_category_id}\n  method: get\n  operationId: getServiceCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/task_categories\n  method: get\n  operationId: listTaskCategories\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/task_categories/{task_category_id}\n  method: get\n  operationId: getTaskCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/technicians\n  method: get\n  operationId: listTechnicians\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/technicians\n  method: post\n  operationId: createTechnician\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/technicians/{technician_id}\n \
  \ method: get\n  operationId: getTechnician\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/technicians/{technician_id}\n  method: patch\n  operationId: updateTechnician\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/crew_members\n  method: get\n  operationId: listCrewMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crew_members/{crew_member_id}\n  method: get\n  operationId: getCrewMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/departments\n  method: get\n  operationId: listDepartments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/departments/{department_id}\n  method: get\n  operationId: getDepartment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/availability/dates\n  method: get\n  operationId: findOpenDates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/availability/time_slots\n  method: get\n  operationId: findOpenTimeSlots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/warranty_plans\n  method: get\n  operationId: listWarrantyPlans\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/warranty_plans/{warranty_plan_id}\n  method: get\n  operationId: getWarrantyPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deletions\n  method: get\n  operationId: listDeletions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/serasystems/agentic-access/serasystems-agentic-access.yml
summary_line: 76 operations · 29 acting
tags:
- Company
- Field Service Management
- Contractors
- HVAC
- Plumbing
- Electrical
- Scheduling
- Home Services
- Software-as-a-Service
---
