---
acting_count: 235
action_class_counts:
  acting: 235
  connected: 241
api_specs:
- filename: red-hat-openshift-builds-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Builds API
  slug: red-hat-openshift-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-builds-api-openapi.yml
- filename: red-hat-openshift-deployment-configs-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Deployment Configs API
  slug: red-hat-openshift-deployment-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-deployment-configs-api-openapi.yml
- filename: red-hat-openshift-image-streams-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Image Streams API
  slug: red-hat-openshift-image-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-image-streams-api-openapi.yml
- filename: red-hat-openshift-projects-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Projects API
  slug: red-hat-openshift-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-projects-api-openapi.yml
- filename: red-hat-openshift-routes-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Routes API
  slug: red-hat-openshift-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-routes-api-openapi.yml
- filename: red-hat-openshift-security-context-constraints-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Security Context Constraints API
  slug: red-hat-openshift-security-context-constraints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-security-context-constraints-api-openapi.yml
- filename: red-hat-openshift-accounts-mgmt-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Accounts Mgmt API
  slug: red-hat-openshift-accounts-mgmt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-accounts-mgmt-api-openapi.yml
- filename: red-hat-openshift-addons-mgmt-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Addons Mgmt API
  slug: red-hat-openshift-addons-mgmt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-addons-mgmt-api-openapi.yml
- filename: red-hat-openshift-authorizations-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Authorizations API
  slug: red-hat-openshift-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-authorizations-api-openapi.yml
- filename: red-hat-openshift-clusters-mgmt-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Clusters Mgmt API
  slug: red-hat-openshift-clusters-mgmt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-clusters-mgmt-api-openapi.yml
- filename: red-hat-openshift-service-logs-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Service Logs API
  slug: red-hat-openshift-service-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-service-logs-api-openapi.yml
- filename: red-hat-openshift-add-ons-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Add Ons API
  slug: red-hat-openshift-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-add-ons-api-openapi.yml
- filename: red-hat-openshift-clusters-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Clusters API
  slug: red-hat-openshift-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-clusters-api-openapi.yml
- filename: red-hat-openshift-identity-providers-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Identity Providers API
  slug: red-hat-openshift-identity-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-identity-providers-api-openapi.yml
- filename: red-hat-openshift-machine-pools-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Machine Pools API
  slug: red-hat-openshift-machine-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-machine-pools-api-openapi.yml
- filename: red-hat-openshift-versions-api-openapi.yml
  format: yaml
  label: Red Hat OpenShift Versions API
  slug: red-hat-openshift-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red-hat-openshift/openapi/red-hat-openshift-versions-api-openapi.yml
consequence_counts:
  physical: 8
  read: 241
  safety-critical: 8
  write: 219
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 8
kind: agentic-access
layout: agentic-access
method: generated
name: Red Hat OpenShift Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/authorizations/v1/export_control_review
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/clusters_mgmt/v1/clusters/{cluster_id}/control_plane
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/clusters_mgmt/v1/clusters/{cluster_id}/control_plane/log_forwarders
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/clusters_mgmt/v1/clusters/{cluster_id}/control_plane/log_forwarders/{log_forwarder_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/clusters_mgmt/v1/clusters/{cluster_id}/control_plane/log_forwarders/{log_forwarder_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/clusters_mgmt/v1/clusters/{cluster_id}/control_plane/upgrade_policies
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/clusters_mgmt/v1/clusters/{cluster_id}/control_plane/upgrade_policies/{control_plane_upgrade_policy_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/clusters_mgmt/v1/clusters/{cluster_id}/control_plane/upgrade_policies/{control_plane_upgrade_policy_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/accounts_mgmt/v1/cluster_transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/accounts_mgmt/v1/cluster_transfers/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/clusters_mgmt/v1/clusters/{cluster_id}/provision_shard
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/clusters_mgmt/v1/clusters/{cluster_id}/provision_shard
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/clusters_mgmt/v1/provision_shards
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/clusters_mgmt/v1/provision_shards/{provision_shard_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/clusters_mgmt/v1/provision_shards/{provision_shard_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /apis/apps.openshift.io/v1/namespaces/{namespace}/deploymentconfigs
operation_count: 476
overview: 'Red Hat OpenShift exposes 476 API operations that an AI agent could call, of which 235 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 241 read, 219 write, 8 physical, and 8 safety-critical.


  8 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Red Hat OpenShift
provider_slug: red-hat-openshift
slug: red-hat-openshift-agentic-access
source_filename: red-hat-openshift-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/red-hat-openshift-accounts-mgmt-api-openapi.yml, openapi/red-hat-openshift-add-ons-api-openapi.yml,\n  openapi/red-hat-openshift-addons-mgmt-api-openapi.yml, openapi/red-hat-openshift-authorizations-api-openapi.yml,\n  openapi/red-hat-openshift-builds-api-openapi.yml, openapi/red-hat-openshift-clusters-api-openapi.yml,\n  openapi/red-hat-openshift-clusters-mgmt-api-openapi.yml, openapi/red-hat-openshift-deployment-configs-api-openapi.yml,\n  openapi/red-hat-openshift-identity-providers-api-openapi.yml, openapi/red-hat-openshift-image-streams-api-openapi.yml,\n  openapi/red-hat-openshift-machine-pools-api-openapi.yml, openapi/red-hat-openshift-projects-api-openapi.yml,\n  openapi/red-hat-openshift-routes-api-openapi.yml, openapi/red-hat-openshift-security-context-constraints-api-openapi.yml,\n  openapi/red-hat-openshift-service-logs-api-openapi.yml, openapi/red-hat-openshift-versions-api-openapi.yml\ndescription: Recommended\
  \ x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 476\n  by_action_class:\n    acting: 235\n    connected: 241\n  by_consequence:\n    write: 219\n    read: 241\n    physical: 8\n    safety-critical: 8\n  human_in_the_loop_required: 8\noperations:\n- path: /api/accounts_mgmt/v1/access_token\n  method: post\n  operationId: postApiAccountsMgmtV1AccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/accounts\n  method: get\n  operationId: getApiAccountsMgmtV1Accounts\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/accounts\n  method: post\n  operationId: postApiAccountsMgmtV1Accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/accounts/{id}\n  method: delete\n  operationId: deleteApiAccountsMgmtV1AccountsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/accounts/{id}\n  method: get\n  operationId: getApiAccountsMgmtV1AccountsById\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/accounts/{id}\n  method: patch\n  operationId: patchApiAccountsMgmtV1AccountsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/accounts/{id}/labels\n  method: get\n  operationId: getApiAccountsMgmtV1AccountsByIdLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/accounts/{id}/labels\n  method: post\n  operationId: postApiAccountsMgmtV1AccountsByIdLabels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/accounts/{id}/labels/{key}\n  method: delete\n  operationId: deleteApiAccountsMgmtV1AccountsByIdLabelsByKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/accounts/{id}/labels/{key}\n  method: get\n  operationId: getApiAccountsMgmtV1AccountsByIdLabelsByKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/accounts/{id}/labels/{key}\n  method: patch\n  operationId: patchApiAccountsMgmtV1AccountsByIdLabelsByKey\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/accounts/{id}/pull_secret_rotation\n  method: get\n  operationId: getApiAccountsMgmtV1AccountsByIdPullSecretRotation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/accounts/{id}/pull_secret_rotation\n  method: post\n  operationId: postApiAccountsMgmtV1AccountsByIdPullSecretRotation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/accounts/{id}/pull_secret_rotation/{rotationId}\n\
  \  method: delete\n  operationId: deleteApiAccountsMgmtV1AccountsByIdPullSecretRotationByRotationId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/accounts/{id}/pull_secret_rotation/{rotationId}\n  method: get\n  operationId: getApiAccountsMgmtV1AccountsByIdPullSecretRotationByRotationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/billing_models\n  method: get\n  operationId: getApiAccountsMgmtV1BillingModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/billing_models/{id}\n\
  \  method: get\n  operationId: getApiAccountsMgmtV1BillingModelsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/capabilities\n  method: get\n  operationId: getApiAccountsMgmtV1Capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/certificates\n  method: post\n  operationId: postApiAccountsMgmtV1Certificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/cloud_resources\n  method: get\n  operationId: getApiAccountsMgmtV1CloudResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/cloud_resources\n\
  \  method: post\n  operationId: postApiAccountsMgmtV1CloudResources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/cloud_resources/{id}\n  method: delete\n  operationId: deleteApiAccountsMgmtV1CloudResourcesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/cloud_resources/{id}\n  method: get\n  operationId: getApiAccountsMgmtV1CloudResourcesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/accounts_mgmt/v1/cloud_resources/{id}\n  method: patch\n  operationId: patchApiAccountsMgmtV1CloudResourcesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/cluster_authorizations\n  method: post\n  operationId: postApiAccountsMgmtV1ClusterAuthorizations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/cluster_registrations\n  method: post\n  operationId: postApiAccountsMgmtV1ClusterRegistrations\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/cluster_transfers\n  method: get\n  operationId: getApiAccountsMgmtV1ClusterTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/cluster_transfers\n  method: post\n  operationId: postApiAccountsMgmtV1ClusterTransfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/cluster_transfers/{id}\n\
  \  method: patch\n  operationId: patchApiAccountsMgmtV1ClusterTransfersById\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/config/skus\n  method: get\n  operationId: getApiAccountsMgmtV1ConfigSkus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/config/skus\n  method: post\n  operationId: postApiAccountsMgmtV1ConfigSkus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/config/skus/{id}\n  method: delete\n  operationId: deleteApiAccountsMgmtV1ConfigSkusById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/config/skus/{id}\n  method: get\n  operationId: getApiAccountsMgmtV1ConfigSkusById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/config/skus/{id}\n  method: patch\n  operationId: patchApiAccountsMgmtV1ConfigSkusById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/current_account\n  method: get\n  operationId: getApiAccountsMgmtV1CurrentAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/default_capabilities\n  method: get\n  operationId: getApiAccountsMgmtV1DefaultCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/default_capabilities\n  method: post\n  operationId: postApiAccountsMgmtV1DefaultCapabilities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/accounts_mgmt/v1/default_capabilities/{name}\n  method: delete\n  operationId: deleteApiAccountsMgmtV1DefaultCapabilitiesByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/default_capabilities/{name}\n  method: get\n  operationId: getApiAccountsMgmtV1DefaultCapabilitiesByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/default_capabilities/{name}\n  method: patch\n  operationId: patchApiAccountsMgmtV1DefaultCapabilitiesByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/deleted_subscriptions\n  method: get\n  operationId: getApiAccountsMgmtV1DeletedSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/deleted_subscriptions/{id}\n  method: get\n  operationId: getApiAccountsMgmtV1DeletedSubscriptionsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/entitlement_certificates\n  method: post\n  operationId: postApiAccountsMgmtV1EntitlementCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/errors\n\
  \  method: get\n  operationId: getApiAccountsMgmtV1Errors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/errors/{id}\n  method: get\n  operationId: getApiAccountsMgmtV1ErrorsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/feature_toggles/{id}/query\n  method: post\n  operationId: postApiAccountsMgmtV1FeatureTogglesByIdQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/labels\n  method: get\n  operationId: getApiAccountsMgmtV1Labels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/landing_page/self_service\n\
  \  method: get\n  operationId: getApiAccountsMgmtV1LandingPageSelfService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/metrics\n  method: get\n  operationId: getApiAccountsMgmtV1Metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/notify_details\n  method: post\n  operationId: postApiAccountsMgmtV1NotifyDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/organizations\n  method: get\n  operationId: getApiAccountsMgmtV1Organizations\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations\n  method: post\n  operationId: postApiAccountsMgmtV1Organizations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/organizations/{id}\n  method: get\n  operationId: getApiAccountsMgmtV1OrganizationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations/{id}\n  method: patch\n  operationId: patchApiAccountsMgmtV1OrganizationsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/organizations/{id}/labels\n  method: get\n  operationId: getApiAccountsMgmtV1OrganizationsByIdLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations/{id}/labels\n  method: post\n  operationId: postApiAccountsMgmtV1OrganizationsByIdLabels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/organizations/{id}/labels/{key}\n  method: delete\n  operationId: deleteApiAccountsMgmtV1OrganizationsByIdLabelsByKey\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/organizations/{id}/labels/{key}\n  method: get\n  operationId: getApiAccountsMgmtV1OrganizationsByIdLabelsByKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations/{id}/labels/{key}\n  method: patch\n  operationId: patchApiAccountsMgmtV1OrganizationsByIdLabelsByKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/organizations/{id}/summary_dashboard\n\
  \  method: get\n  operationId: getApiAccountsMgmtV1OrganizationsByIdSummaryDashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/account_group_assignments\n  method: get\n  operationId: getApiAccountsMgmtV1OrganizationsByOrgIdAccountGroupAssignments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/account_group_assignments\n  method: post\n  operationId: postApiAccountsMgmtV1OrganizationsByOrgIdAccountGroupAssignments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/accounts_mgmt/v1/organizations/{orgId}/account_group_assignments/{acctGrpAsgnId}\n  method: delete\n  operationId: deleteApiAccountsMgmtV1OrganizationsByOrgIdAccountGroupAssignmentsByAcctGrpAsgnId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/account_group_assignments/{acctGrpAsgnId}\n  method: get\n  operationId: getApiAccountsMgmtV1OrganizationsByOrgIdAccountGroupAssignmentsByAcctGrpAsgnId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/account_groups\n  method: get\n  operationId: getApiAccountsMgmtV1OrganizationsByOrgIdAccountGroups\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/account_groups\n  method: post\n  operationId: postApiAccountsMgmtV1OrganizationsByOrgIdAccountGroups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/account_groups/{acctGrpId}\n  method: delete\n  operationId: deleteApiAccountsMgmtV1OrganizationsByOrgIdAccountGroupsByAcctGrpId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/account_groups/{acctGrpId}\n  method: get\n  operationId: getApiAccountsMgmtV1OrganizationsByOrgIdAccountGroupsByAcctGrpId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/account_groups/{acctGrpId}\n  method: patch\n  operationId: patchApiAccountsMgmtV1OrganizationsByOrgIdAccountGroupsByAcctGrpId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/consumed_quota\n  method: get\n  operationId: getApiAccountsMgmtV1OrganizationsByOrgIdConsumedQuota\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/quota_cost\n  method: get\n  operationId: getApiAccountsMgmtV1OrganizationsByOrgIdQuotaCost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/resource_quota\n  method: get\n  operationId: getApiAccountsMgmtV1OrganizationsByOrgIdResourceQuota\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/resource_quota\n  method: post\n  operationId: postApiAccountsMgmtV1OrganizationsByOrgIdResourceQuota\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/resource_quota/{quotaId}\n  method: delete\n  operationId: deleteApiAccountsMgmtV1OrganizationsByOrgIdResourceQuotaByQuotaId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/resource_quota/{quotaId}\n  method: get\n  operationId: getApiAccountsMgmtV1OrganizationsByOrgIdResourceQuotaByQuotaId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/organizations/{orgId}/resource_quota/{quotaId}\n  method: patch\n  operationId: patchApiAccountsMgmtV1OrganizationsByOrgIdResourceQuotaByQuotaId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/plans\n  method: get\n  operationId: getApiAccountsMgmtV1Plans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/plans/{id}\n  method: get\n  operationId: getApiAccountsMgmtV1PlansById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/pull_secrets\n  method: post\n  operationId: postApiAccountsMgmtV1PullSecrets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/pull_secrets/{externalResourceId}\n  method: delete\n  operationId: deleteApiAccountsMgmtV1PullSecretsByExternalResourceId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/quota_authorizations\n  method: post\n  operationId: postApiAccountsMgmtV1QuotaAuthorizations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/quota_cost\n\
  \  method: get\n  operationId: getApiAccountsMgmtV1QuotaCost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/quota_rules\n  method: get\n  operationId: getApiAccountsMgmtV1QuotaRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/quotas\n  method: get\n  operationId: getApiAccountsMgmtV1Quotas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/quotas\n  method: post\n  operationId: postApiAccountsMgmtV1Quotas\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/quotas/{id}\n  method: delete\n  operationId: deleteApiAccountsMgmtV1QuotasById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/quotas/{id}\n  method: get\n  operationId: getApiAccountsMgmtV1QuotasById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/quotas/{id}\n  method: patch\n  operationId: patchApiAccountsMgmtV1QuotasById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/regions\n  method: get\n  operationId: getApiAccountsMgmtV1Regions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/regions/summary\n  method: get\n  operationId: getApiAccountsMgmtV1RegionsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/registries\n  method: get\n  operationId: getApiAccountsMgmtV1Registries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/registries/{id}\n  method: get\n  operationId: getApiAccountsMgmtV1RegistriesById\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/registry_credentials\n  method: get\n  operationId: getApiAccountsMgmtV1RegistryCredentials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts_mgmt/v1/registry_credentials\n  method: post\n  operationId: postApiAccountsMgmtV1RegistryCredentials\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/registry_credentials/{id}\n  method: delete\n  operationId: deleteApiAccountsMgmtV1RegistryCredentialsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts_mgmt/v1/registry_credentials/{id}\n  method: get\n  operationId: getApiAccountsMgmtV1RegistryCredentialsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (163 KB total) ---\n# Full source: https://artifacts.apis.io/red-hat-openshift/agentic-access/red-hat-openshift-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/red-hat-openshift/agentic-access/red-hat-openshift-agentic-access.yml
summary_line: 476 operations · 235 acting · 8 human-in-the-loop
tags:
- Containers
- Enterprise
- Hybrid Cloud
- Kubernetes
- Platform-as-a-Service
- Red Hat
---
