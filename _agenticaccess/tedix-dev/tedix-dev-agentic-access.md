---
acting_count: 36
action_class_counts:
  acting: 36
  connected: 41
api_specs:
- filename: tedix-dev-app-adapters-api-openapi.yml
  format: yaml
  label: Tedix App Adapters API
  slug: tedix-dev-app-adapters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-app-adapters-api-openapi.yml
- filename: tedix-dev-app-tools-api-openapi.yml
  format: yaml
  label: Tedix App Tools API
  slug: tedix-dev-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-app-tools-api-openapi.yml
- filename: tedix-dev-apps-api-openapi.yml
  format: yaml
  label: Tedix Apps API
  slug: tedix-dev-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-apps-api-openapi.yml
- filename: tedix-dev-audit-api-openapi.yml
  format: yaml
  label: Tedix Audit API
  slug: tedix-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-audit-api-openapi.yml
- filename: tedix-dev-billing-api-openapi.yml
  format: yaml
  label: Tedix Billing API
  slug: tedix-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-billing-api-openapi.yml
- filename: tedix-dev-catalog-api-openapi.yml
  format: yaml
  label: Tedix Catalog API
  slug: tedix-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-catalog-api-openapi.yml
- filename: tedix-dev-members-api-openapi.yml
  format: yaml
  label: Tedix Members API
  slug: tedix-dev-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-members-api-openapi.yml
- filename: tedix-dev-org-usage-api-openapi.yml
  format: yaml
  label: Tedix Org Usage API
  slug: tedix-dev-org-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-org-usage-api-openapi.yml
- filename: tedix-dev-organizations-api-openapi.yml
  format: yaml
  label: Tedix Organizations API
  slug: tedix-dev-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-organizations-api-openapi.yml
- filename: tedix-dev-tedi-app-assignments-api-openapi.yml
  format: yaml
  label: Tedix Tedi App Assignments API
  slug: tedix-dev-tedi-app-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-tedi-app-assignments-api-openapi.yml
- filename: tedix-dev-tedi-usage-api-openapi.yml
  format: yaml
  label: Tedix Tedi Usage API
  slug: tedix-dev-tedi-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-tedi-usage-api-openapi.yml
- filename: tedix-dev-tedis-api-openapi.yml
  format: yaml
  label: Tedix Tedis API
  slug: tedix-dev-tedis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-tedis-api-openapi.yml
- filename: tedix-dev-templates-api-openapi.yml
  format: yaml
  label: Tedix Templates API
  slug: tedix-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-templates-api-openapi.yml
- filename: tedix-dev-tenant-catalog-api-openapi.yml
  format: yaml
  label: Tedix Tenant Catalog API
  slug: tedix-dev-tenant-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-tenant-catalog-api-openapi.yml
consequence_counts:
  physical: 3
  read: 41
  safety-critical: 1
  write: 32
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Tedix Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /organizations/{organizationId}/members/{memberId}/permissions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /apps/{appId}/tools/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/top-ups/checkout
operation_count: 77
overview: 'Tedix exposes 77 API operations that an AI agent could call, of which 36 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 41 read, 32 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tedix
provider_slug: tedix-dev
slug: tedix-dev-agentic-access
source_filename: tedix-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/tedix-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 77\n  by_action_class:\n    acting: 36\n    connected: 41\n  by_consequence:\n    physical: 3\n    write: 32\n    read: 41\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /billing/checkout\n  method: post\n  operationId: billing.createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/top-ups/checkout\n\
  \  method: post\n  operationId: billing.createTopUpCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/portal\n  method: post\n  operationId: billing.createPortal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/plans\n  method: get\n  operationId: billing.listPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/top-ups\n  method:\
  \ get\n  operationId: billing.listTopUpPacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/overview\n  method: get\n  operationId: billing.getOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/cli-workspace/{slug}\n  method: get\n  operationId: organizations.resolveCliWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/mine\n  method: get\n  operationId: organizations.listMine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/mine/all\n  method: get\n  operationId: organizations.listAllMine\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}\n  method: get\n  operationId: organizations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}\n  method: patch\n  operationId: organizations.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}\n  method: delete\n  operationId: organizations.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/slug/{slug}\n  method: get\n  operationId: organizations.getBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/slug-check/{slug}\n  method: get\n  operationId: organizations.isSlugAvailable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations\n  method: post\n  operationId: organizations.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/cancel\n  method: post\n  operationId:\
  \ organizations.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/features\n  method: get\n  operationId: organizations.getFeatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/can-create-app\n  method: get\n  operationId: organizations.canCreateApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/members\n  method: get\n  operationId: members.listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/members/{memberId}\n  method: get\n  operationId: members.getMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/members/{memberId}\n  method: delete\n  operationId: members.removeMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/members/invite\n  method: post\n  operationId: members.inviteMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/members/{memberId}/role\n  method: patch\n  operationId: members.updateMemberRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/members/{memberId}/permissions\n  method: put\n  operationId: members.setMemberPermissions\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /organizations/invitations/{memberId}/accept\n  method:\
  \ post\n  operationId: members.acceptInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps\n  method: get\n  operationId: apps.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps\n  method: post\n  operationId: apps.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}\n  method: get\n  operationId: apps.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}\n  method: patch\n  operationId: apps.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}\n  method: delete\n  operationId: apps.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/slug/{slug}\n  method: get\n  operationId: apps.getBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/slug-check/{slug}\n\
  \  method: get\n  operationId: apps.isSlugAvailable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/adapters\n  method: get\n  operationId: appAdapters.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/adapters\n  method: post\n  operationId: appAdapters.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/adapters/{adapterId}\n  method: get\n  operationId: appAdapters.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /apps/{appId}/adapters/{adapterId}\n  method: patch\n  operationId: appAdapters.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/adapters/{adapterId}\n  method: delete\n  operationId: appAdapters.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/adapters/preflight\n  method: post\n  operationId: appAdapters.preflight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/tools\n  method: get\n  operationId: appTools.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/tools\n  method: post\n  operationId: appTools.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/tools/{toolId}\n  method: get\n  operationId: appTools.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/tools/{toolId}\n  method: patch\n  operationId:\
  \ appTools.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/tools/{toolId}\n  method: delete\n  operationId: appTools.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/tools/order\n  method: put\n  operationId: appTools.reorder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}/tools/preflight\n  method: post\n  operationId: appTools.preflight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates\n  method: get\n  operationId: templates.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{templateId}\n  method: get\n  operationId: templates.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/apply\n  method: post\n  operationId: templates.apply\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tedis\n  method: get\n  operationId: tedis.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tedis\n  method: post\n  operationId: tedis.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tedis/{tediId}\n  method: get\n  operationId: tedis.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tedis/{tediId}\n\
  \  method: patch\n  operationId: tedis.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tedis/{tediId}\n  method: delete\n  operationId: tedis.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tedis/{tediId}/status\n  method: get\n  operationId: tedis.getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tedi-app-assignments/by-app/{appId}\n  method: get\n  operationId: tediAppAssignments.listByApp\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tedi-app-assignments/by-tedi/{tediId}\n  method: get\n  operationId: tediAppAssignments.listByTedi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tedi-app-assignments\n  method: post\n  operationId: tediAppAssignments.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tedi-app-assignments/{assignmentId}\n  method: delete\n  operationId: tediAppAssignments.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tedi-app-assignments/{assignmentId}\n  method: patch\n  operationId: tediAppAssignments.updateRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organizationId}/usage\n  method: get\n  operationId: orgUsage.getOrgUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/cost-drilldown\n  method: get\n  operationId: orgUsage.getCostDrilldown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /organizations/{organizationId}/billing-ledger\n  method: get\n  operationId: orgUsage.getBillingLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tedis/{tediId}/usage\n  method: get\n  operationId: tediUsage.getTediUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tedis/{tediId}/call-costs\n  method: get\n  operationId: tediUsage.getCallCosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/apps\n  method: get\n  operationId: catalog.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/apps/{slug}\n\
  \  method: get\n  operationId: catalog.getBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/categories\n  method: get\n  operationId: catalog.getCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/stats\n  method: get\n  operationId: catalog.getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/health-summary\n  method: get\n  operationId: catalog.getHealthSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/apps/{catalogAppId}/install\n  method: post\n  operationId: catalog.installFromCatalog\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /catalog/tenant-openapi-mcp-app\n  method: post\n  operationId: catalog.createTenantOpenApiMcpApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /catalog/install-tenant-mcp-app\n  method: post\n  operationId: tenantCatalog.installTenantMcpApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /catalog/install-tenant-mcp-apps\n  method: post\n  operationId: tenantCatalog.installTenantMcpApps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /catalog/uninstall-tenant-mcp-app\n  method: post\n  operationId: tenantCatalog.uninstallTenantMcpApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audit\n  method: get\n  operationId: audit.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /audit/export\n  method: get\n  operationId: audit.export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit/resource/{resourceType}/{resourceId}\n  method: get\n  operationId: audit.getByResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tedix-dev/agentic-access/tedix-dev-agentic-access.yml
summary_line: 77 operations · 36 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Enterprise
- Infrastructure
- Collaboration
- Data Governance
---
