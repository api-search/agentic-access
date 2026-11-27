---
acting_count: 66
action_class_counts:
  acting: 66
  connected: 56
api_specs:
- filename: cudo-compute-billing-api-openapi.yml
  format: yaml
  label: CUDO Compute Billing API
  slug: cudo-compute-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-billing-api-openapi.yml
- filename: cudo-compute-disks-api-openapi.yml
  format: yaml
  label: CUDO Compute Disks API
  slug: cudo-compute-disks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-disks-api-openapi.yml
- filename: cudo-compute-images-api-openapi.yml
  format: yaml
  label: CUDO Compute Images API
  slug: cudo-compute-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-images-api-openapi.yml
- filename: cudo-compute-networks-api-openapi.yml
  format: yaml
  label: CUDO Compute Networks API
  slug: cudo-compute-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-networks-api-openapi.yml
- filename: cudo-compute-ssh-keys-api-openapi.yml
  format: yaml
  label: CUDO Compute SSH Keys API
  slug: cudo-compute-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-ssh-keys-api-openapi.yml
- filename: cudo-compute-virtual-machines-api-openapi.yml
  format: yaml
  label: CUDO Compute Virtual Machines API
  slug: cudo-compute-virtual-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-virtual-machines-api-openapi.yml
- filename: cudo-compute-api-keys-api-openapi.yml
  format: yaml
  label: CUDO Compute API keys API
  slug: cudo-compute-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-api-keys-api-openapi.yml
- filename: cudo-compute-clusters-api-openapi.yml
  format: yaml
  label: CUDO Compute Clusters API
  slug: cudo-compute-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-clusters-api-openapi.yml
- filename: cudo-compute-machines-api-openapi.yml
  format: yaml
  label: CUDO Compute Machines API
  slug: cudo-compute-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-machines-api-openapi.yml
- filename: cudo-compute-object-storage-api-openapi.yml
  format: yaml
  label: CUDO Compute Object storage API
  slug: cudo-compute-object-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-object-storage-api-openapi.yml
- filename: cudo-compute-projects-api-openapi.yml
  format: yaml
  label: CUDO Compute Projects API
  slug: cudo-compute-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-projects-api-openapi.yml
- filename: cudo-compute-resources-api-openapi.yml
  format: yaml
  label: CUDO Compute Resources API
  slug: cudo-compute-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-resources-api-openapi.yml
- filename: cudo-compute-users-api-openapi.yml
  format: yaml
  label: CUDO Compute Users API
  slug: cudo-compute-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-users-api-openapi.yml
- filename: cudo-compute-volumes-api-openapi.yml
  format: yaml
  label: CUDO Compute Volumes API
  slug: cudo-compute-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cudo-compute/openapi/cudo-compute-volumes-api-openapi.yml
consequence_counts:
  physical: 6
  read: 56
  safety-critical: 5
  write: 55
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: CUDO Compute Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{projectId}/cluster-machines/{id}:reboot
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{projectId}/networks/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{projectId}/vms/{id}/reboot
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{projectId}/vms/{id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/{projectId}/vms/{id}/terminate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing-accounts/{id}/credit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing-accounts/{id}/credit-checkout-session
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/billing-accounts/{id}/payment-methods/{paymentMethodId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing-accounts/{id}/payment-methods/{paymentMethodId}/set-default
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{projectId}/machines/{id}/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{projectId}/vm/{id}/commit
operation_count: 122
overview: 'CUDO Compute exposes 122 API operations that an AI agent could call, of which 66 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 56 read, 55 write, 6 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CUDO Compute
provider_slug: cudo-compute
slug: cudo-compute-agentic-access
source_filename: cudo-compute-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/cudo-compute-api-keys-api-openapi.yml, openapi/cudo-compute-billing-api-openapi.yml,\n  openapi/cudo-compute-clusters-api-openapi.yml, openapi/cudo-compute-disks-api-openapi.yml,\n  openapi/cudo-compute-images-api-openapi.yml, openapi/cudo-compute-machines-api-openapi.yml,\n  openapi/cudo-compute-networks-api-openapi.yml, openapi/cudo-compute-object-storage-api-openapi.yml,\n  openapi/cudo-compute-projects-api-openapi.yml, openapi/cudo-compute-resources-api-openapi.yml,\n  openapi/cudo-compute-ssh-keys-api-openapi.yml, openapi/cudo-compute-users-api-openapi.yml,\n  openapi/cudo-compute-virtual-machines-api-openapi.yml, openapi/cudo-compute-volumes-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 122\n  by_action_class:\n    connected: 56\n    acting: 66\n  by_consequence:\n    read: 56\n    write: 55\n    physical: 6\n    safety-critical: 5\n  human_in_the_loop_required: 5\noperations:\n- path: /v1/api-keys\n  method: get\n  operationId: ListApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: post\n  operationId: GenerateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{name}\n  method: delete\n  operationId: DeleteApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts\n  method: get\n  operationId: ListBillingAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts\n  method: post\n  operationId: CreateBillingAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{billingAccountId}/spend/details\n  method: get\n  operationId: GetBillingAccountSpendDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{id}\n\
  \  method: delete\n  operationId: DeleteBillingAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{id}\n  method: get\n  operationId: GetBillingAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{id}\n  method: patch\n  operationId: UpdateBillingAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{id}:add-permission\n  method: post\n  operationId:\
  \ AddBillingAccountPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{id}:list-permissions\n  method: get\n  operationId: GetBillingAccountPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{id}:remove-permission\n  method: post\n  operationId: RemoveBillingAccountPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{id}:undelete\n\
  \  method: post\n  operationId: UndeleteBillingAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{id}/credit\n  method: post\n  operationId: CreateBillingAccountCreditPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{id}/credit-balance-transactions\n  method: get\n  operationId: ListBillingAccountCreditBalanceTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{id}/credit-checkout-session\n  method: post\n  operationId: CreateBillingAccountCreditCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{id}/details\n  method: get\n  operationId: GetBillingAccountDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{id}/payment-methods\n  method: get\n  operationId: GetBillingAccountPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/billing-accounts/{id}/payment-methods/{paymentMethodId}\n  method: delete\n  operationId: RemoveBillingAccountPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{id}/payment-methods/{paymentMethodId}/set-default\n  method: post\n  operationId: SetBillingAccountDefaultPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing-accounts/{id}/projects\n\
  \  method: get\n  operationId: ListBillingAccountProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{id}/setup-intent\n  method: get\n  operationId: GetBillingAccountSetupIntent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/{id}/transactions\n  method: get\n  operationId: ListBillingAccountTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing-accounts/invoices/outstanding\n  method: get\n  operationId: ListOutstandingInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices\n  method: get\n\
  \  operationId: ListInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/data-centers/{dataCenterId}/machine-types/{machineTypeId}\n  method: get\n  operationId: GetClusterMachineType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clusters/machine-types\n  method: get\n  operationId: ListClusterMachineTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/cluster-machines/{id}\n  method: delete\n  operationId: DeleteClusterMachine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/cluster-machines/{id}\n  method: patch\n  operationId: UpdateClusterMachine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/cluster-machines/{id}:reboot\n  method: post\n  operationId: RebootClusterMachine\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/projects/{projectId}/cluster-machines/{id}:rename\n  method: post\n  operationId: RenameClusterMachine\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/clusters\n  method: get\n  operationId: ListClusters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/clusters\n  method: post\n  operationId: CreateCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/clusters/{id}\n  method: delete\n  operationId: DeleteCluster\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/clusters/{id}\n  method: get\n  operationId: GetCluster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/clusters/{id}\n  method: patch\n  operationId: UpdateCluster\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/disks\n  method: get\n  operationId: ListDisks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/disks\n  method: post\n  operationId: CreateStorageDisk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/disks/{id}\n  method: delete\n  operationId: DeleteStorageDisk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/disks/{id}\n  method: get\n  operationId: GetDisk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/vms/{id}/disks\n  method: patch\n  operationId: ResizeVMDisk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/images\n  method: get\n  operationId: ListPrivateVMImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/images\n  method: post\n  operationId: CreatePrivateVMImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/projects/{projectId}/images/{id}\n  method: delete\n  operationId: DeletePrivateVMImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/images/{id}\n  method: get\n  operationId: GetPrivateVMImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/images/{id}\n  method: post\n  operationId: UpdatePrivateVMImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /v1/vms/public-images\n  method: get\n  operationId: ListPublicVMImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/machines-types\n  method: get\n  operationId: ListMachineTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/machines/operating-systems\n  method: get\n  operationId: ListMachineOperatingSystems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/machines\n  method: get\n  operationId: ListMachines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/machines\n  method: post\n\
  \  operationId: CreateMachine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/machines/{id}\n  method: delete\n  operationId: DeleteMachine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/machines/{id}\n  method: get\n  operationId: GetMachine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/machines/{id}\n  method: patch\n  operationId: UpdateMachine\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/machines/{id}/deploy\n  method: post\n  operationId: DeployMachineOS\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/networks\n  method: get\n  operationId: ListNetworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/networks\n  method: post\n\
  \  operationId: CreateNetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/networks/{id}\n  method: delete\n  operationId: DeleteNetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/networks/{id}\n  method: get\n  operationId: GetNetwork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/networks/{id}/start\n  method: post\n  operationId:\
  \ StartNetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/networks/{id}/stop\n  method: post\n  operationId: StopNetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/projects/{projectId}/security-groups\n  method: get\n  operationId: ListSecurityGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/security-groups\n\
  \  method: post\n  operationId: CreateSecurityGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/security-groups/{id}\n  method: delete\n  operationId: DeleteSecurityGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/security-groups/{id}\n  method: get\n  operationId: GetSecurityGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/security-groups/{id}\n\
  \  method: patch\n  operationId: UpdateSecurityGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/object-storage/buckets\n  method: get\n  operationId: ListObjectStorageBuckets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/object-storage/buckets/{dataCenterId}/{id}\n  method: get\n  operationId: GetObjectStorageBucket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/object-storage/session-key/{dataCenterId}\n  method: get\n  operationId: GetObjectStorageSessionKey\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/object-storage/users\n  method: get\n  operationId: ListObjectStorageUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/object-storage/users/{dataCenterId}\n  method: post\n  operationId: CreateObjectStorageUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/object-storage/users/{dataCenterId}/{id}\n  method: delete\n  operationId: DeleteObjectStorageUser\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/object-storage/users/{dataCenterId}/{id}\n  method: get\n  operationId: GetObjectStorageUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/object-storage/users/{dataCenterId}/{id}\n  method: post\n  operationId: GenerateObjectStorageKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/object-storage/users/{dataCenterId}/{id}/keys/{accessKey}\n  method: delete\n\
  \  operationId: DeleteObjectStorageKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/project/{projectId}/ssh-keys\n  method: get\n  operationId: ListProjectSshKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: get\n  operationId: ListProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: CreateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}\n  method: delete\n  operationId: DeleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}\n  method: get\n  operationId: GetProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}\n  method: patch\n  operationId: UpdateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/projects/{id}:add-permission\n  method: post\n  operationId: AddProjectPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}:list-permissions\n  method: get\n  operationId: GetProjectPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}:remove-permission\n  method: post\n  operationId: RemoveProjectPermission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/resources/search\n  method: get\n  operationId: SearchResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ssh-keys\n  method: get\n  operationId: ListSshKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ssh-keys\n  method: post\n  operationId: CreateSshKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ssh-keys/{id}\n  method: delete\n  operationId: DeleteSshKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ssh-keys/{id}\n  method: get\n  operationId: GetSshKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth\n  method: delete\n  operationId: DeleteUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth\n  method: get\n  operationId: Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/count-vms\n  method: get\n  operationId: CountVMs\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/disk/{id}/attach\n  method: patch\n  operationId: AttachStorageDisk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/disk/{id}/detach\n  method: put\n  operationId: DetachStorageDisk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/vm\n  method: post\n  operationId: CreateVM\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/vm/{id}/authorized-ssh-keys\n  method: post\n  operationId: UpdateVMAuthorizedSSHKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/vm/{id}/commit\n  method: post\n  operationId: CommitVM\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/vm/{id}/expire-time\n  method: post\n  operationId: UpdateVMExpireTime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/vm/{id}/metadata\n  method: post\n  operationId: UpdateVMMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/vm/{id}/password\n  method: post\n  operationId: UpdateVMPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/vm/{id}/security-group/attach\n  method: patch\n  operationId: AttachSecurityGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/vm/{id}/security-group/detach\n  method: patch\n  operationId: DetachSecurityGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (37 KB total)\
  \ ---\n# Full source: https://artifacts.apis.io/cudo-compute/agentic-access/cudo-compute-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/cudo-compute/agentic-access/cudo-compute-agentic-access.yml
summary_line: 122 operations · 66 acting · 5 human-in-the-loop
tags:
- GPU
- Cloud Compute
- Infrastructure
- Virtual Machines
- Marketplace
---
