---
acting_count: 28
action_class_counts:
  acting: 28
  connected: 21
api_specs:
- filename: subcenter-io-activity-api-openapi.yml
  format: yaml
  label: SubCenter.io Activity API
  slug: subcenter-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-activity-api-openapi.yml
- filename: subcenter-io-clients-api-openapi.yml
  format: yaml
  label: SubCenter.io Clients API
  slug: subcenter-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-clients-api-openapi.yml
- filename: subcenter-io-exports-api-openapi.yml
  format: yaml
  label: SubCenter.io Exports API
  slug: subcenter-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-exports-api-openapi.yml
- filename: subcenter-io-invoices-api-openapi.yml
  format: yaml
  label: SubCenter.io Invoices API
  slug: subcenter-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-invoices-api-openapi.yml
- filename: subcenter-io-people-api-openapi.yml
  format: yaml
  label: SubCenter.io People API
  slug: subcenter-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-people-api-openapi.yml
- filename: subcenter-io-seats-api-openapi.yml
  format: yaml
  label: SubCenter.io Seats API
  slug: subcenter-io-seats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-seats-api-openapi.yml
- filename: subcenter-io-tools-api-openapi.yml
  format: yaml
  label: SubCenter.io Tools API
  slug: subcenter-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-tools-api-openapi.yml
- filename: subcenter-io-webhooks-api-openapi.yml
  format: yaml
  label: SubCenter.io Webhooks API
  slug: subcenter-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-webhooks-api-openapi.yml
- filename: subcenter-io-workspace-api-openapi.yml
  format: yaml
  label: SubCenter.io Workspace API
  slug: subcenter-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-workspace-api-openapi.yml
consequence_counts:
  physical: 6
  read: 21
  safety-critical: 1
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: SubCenter.io Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /workspaces/{workspace_id}/clients/{id}/archive
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspace_id}/invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspace_id}/invoices/{id}/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspace_id}/invoices/{id}/reject
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspace_id}/invoices/{id}/restore
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspace_id}/invoices/{id}/send_to_accounting
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /workspaces/{workspace_id}/webhooks/{id}/test
operation_count: 49
overview: 'SubCenter.io exposes 49 API operations that an AI agent could call, of which 28 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 21 write, 6 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SubCenter.io
provider_slug: subcenter-io
slug: subcenter-io-agentic-access
source_filename: subcenter-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/subcenter-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected: 21\n    acting: 28\n  by_consequence:\n    read: 21\n    write: 21\n    physical: 6\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /workspaces\n  method: get\n  operationId: listWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}\n  method: get\n  operationId: getWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/summary\n  method: get\n  operationId: getSpendSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/renewals\n  method: get\n  operationId: listRenewals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/bill_back\n  method: get\n  operationId: getBillBack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/tools\n  method: post\n  operationId: createTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/tools/{id}\n  method: get\n  operationId: getTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/tools/{id}\n  method: patch\n  operationId: updateTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/tools/{id}\n  method: delete\n  operationId: deleteTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/tools/{id}/cancel\n  method: post\n  operationId: cancelTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/tools/{id}/keep\n  method: post\n  operationId: keepTool\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/tools/{id}/reactivate\n  method: post\n  operationId: reactivateTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/tools/{tool_id}/seats\n  method: get\n  operationId: listSeats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/tools/{tool_id}/seats\n\
  \  method: post\n  operationId: assignSeat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/tools/{tool_id}/seats/{id}\n  method: delete\n  operationId: releaseSeat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n\
  \    - read\n- path: /workspaces/{workspace_id}/invoices\n  method: post\n  operationId: uploadInvoices\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/invoices/{id}\n  method: get\n  operationId: getInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/invoices/{id}/file\n  method: get\n  operationId: getInvoiceFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path:\
  \ /workspaces/{workspace_id}/invoices/{id}/confirm\n  method: post\n  operationId: confirmInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/invoices/{id}/reject\n  method: post\n  operationId: dismissInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/invoices/{id}/restore\n  method: post\n  operationId:\
  \ restoreInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/invoices/{id}/send_to_accounting\n  method: post\n  operationId: sendInvoiceToAccounting\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/people\n  method: get\n  operationId: listPeople\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/people/{id}/offboard\n  method: post\n  operationId: offboardPerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/members/{id}\n  method: patch\n  operationId: changeMemberRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/members/{id}\n  method: delete\n  operationId: removeMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/invitations\n  method: get\n  operationId: listInvitations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/invitations\n  method: post\n  operationId: invitePerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/invitations/{id}\n  method: delete\n  operationId: cancelInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/clients\n  method: get\n  operationId: listClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/clients\n  method: post\n  operationId: createClient\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/clients/{id}\n  method: get\n  operationId: getClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/clients/{id}\n  method: patch\n  operationId: renameClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/clients/{id}/archive\n  method: post\n  operationId:\
  \ archiveClient\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/clients/{id}/unarchive\n  method: post\n  operationId: unarchiveClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/exports\n  method: get\n  operationId: listExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n   \
  \ scope:\n    - read\n- path: /workspaces/{workspace_id}/exports\n  method: post\n  operationId: createExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/exports/{id}\n  method: get\n  operationId: getExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/events\n  method: get\n  operationId: listActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/membership\n  method: patch\n  operationId:\
  \ updateOwnMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/webhooks/{id}\n\
  \  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/webhooks/{id}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n- path: /workspaces/{workspace_id}/webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n \
  \   - read\n- path: /workspaces/{workspace_id}/webhooks/{id}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - read\n"
source_yaml_url: https://artifacts.apis.io/subcenter-io/agentic-access/subcenter-io-agentic-access.yml
summary_line: 49 operations · 28 acting · 1 human-in-the-loop
tags:
- Team Expense Tracking
- Privacy
---
