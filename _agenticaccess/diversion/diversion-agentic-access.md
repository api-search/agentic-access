---
acting_count: 38
action_class_counts:
  acting: 38
  connected: 34
api_specs:
- filename: diversion-analytics-api-openapi.yml
  format: yaml
  label: Diversion Analytics API
  slug: diversion-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-analytics-api-openapi.yml
- filename: diversion-authentication-api-openapi.yml
  format: yaml
  label: Diversion Authentication API
  slug: diversion-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-authentication-api-openapi.yml
- filename: diversion-collaborators-api-openapi.yml
  format: yaml
  label: Diversion Collaborators API
  slug: diversion-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-collaborators-api-openapi.yml
- filename: diversion-debug-api-openapi.yml
  format: yaml
  label: Diversion Debug API
  slug: diversion-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-debug-api-openapi.yml
- filename: diversion-file-mutation-api-openapi.yml
  format: yaml
  label: Diversion File Mutation API
  slug: diversion-file-mutation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-file-mutation-api-openapi.yml
- filename: diversion-github-app-integration-api-openapi.yml
  format: yaml
  label: Diversion Github App Integration API
  slug: diversion-github-app-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-github-app-integration-api-openapi.yml
- filename: diversion-repository-branch-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Branch Manipulation API
  slug: diversion-repository-branch-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-branch-manipulation-api-openapi.yml
- filename: diversion-repository-commit-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Commit Manipulation API
  slug: diversion-repository-commit-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-commit-manipulation-api-openapi.yml
- filename: diversion-repository-content-comparison-api-openapi.yml
  format: yaml
  label: Diversion Repository Content Comparison API
  slug: diversion-repository-content-comparison-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-content-comparison-api-openapi.yml
- filename: diversion-repository-management-api-openapi.yml
  format: yaml
  label: Diversion Repository Management API
  slug: diversion-repository-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-management-api-openapi.yml
- filename: diversion-repository-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Manipulation API
  slug: diversion-repository-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-manipulation-api-openapi.yml
- filename: diversion-repository-merge-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Merge Manipulation API
  slug: diversion-repository-merge-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-merge-manipulation-api-openapi.yml
- filename: diversion-repository-shelves-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Shelves Manipulation API
  slug: diversion-repository-shelves-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-shelves-manipulation-api-openapi.yml
- filename: diversion-repository-tag-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Tag Manipulation API
  slug: diversion-repository-tag-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-tag-manipulation-api-openapi.yml
- filename: diversion-repository-workspace-manipulation-api-openapi.yml
  format: yaml
  label: Diversion Repository Workspace Manipulation API
  slug: diversion-repository-workspace-manipulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-repository-workspace-manipulation-api-openapi.yml
- filename: diversion-support-api-openapi.yml
  format: yaml
  label: Diversion Support API
  slug: diversion-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diversion/openapi/diversion-support-api-openapi.yml
consequence_counts:
  physical: 1
  read: 34
  safety-critical: 3
  write: 34
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Diversion Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /repos/{repo_id}/collaborators/{user_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /repos/{repo_id}/invites/{invite_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /repos/{repo_id}/workspaces/{workspace_id}/reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /repos/{repo_id}/workspaces/{workspace_id}/checkout
operation_count: 72
overview: 'Diversion exposes 72 API operations that an AI agent could call, of which 38 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read, 34 write, 1 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Diversion
provider_slug: diversion
slug: diversion-agentic-access
source_filename: diversion-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: generated\nsource: openapi/diversion-core-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 72\n  by_action_class:\n    connected: 34\n    acting: 38\n  by_consequence:\n    read: 34\n    write: 34\n    physical: 1\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /auth/complete\n  method: get\n  operationId: src.handlers.auth.complete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/poll\n  method: get\n  operationId: src.handlers.auth.poll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /auth/fetch_code\n  method: get\n  operationId: src.handlers.auth.fetch_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/test\n  method: get\n  operationId: src.handlers.auth.test_token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos\n  method: post\n  operationId: src.handlersv2.repo.post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos\n  method: get\n  operationId: src.handlersv2.repo.list_all\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}\n  method: get\n  operationId: src.handlersv2.repo.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}\n  method: delete\n  operationId: src.handlersv2.repo.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/import\n  method: post\n  operationId: src.handlers.integrations.git_import.import_in_background\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/import/check\n  method: post\n  operationId: src.handlers.integrations.git_import.import_verify_url\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/sync\n  method: post\n  operationId: src.handlers.integrations.github.handle_repo_github_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/commits\n  method: get\n  operationId: src.handlersv2.commit.list_all\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/commits/bulk\n  method: get\n  operationId: src.handlersv2.commit.get_bulk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/commits/{commit_id}\n  method: get\n  operationId: src.handlersv2.commit.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/workspaces\n\
  \  method: post\n  operationId: src.handlersv2.workspace.create_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/workspaces\n  method: get\n  operationId: src.handlersv2.workspace.list_all_workspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/workspaces/{workspace_id}\n  method: get\n  operationId: src.handlersv2.workspace.get_workspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /repos/{repo_id}/workspaces/{workspace_id}/rename\n  method: post\n  operationId: src.handlersv2.workspace.rename_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/workspaces/{workspace_id}/checkout\n  method: post\n  operationId: src.handlersv2.workspace.checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/workspaces/{workspace_id}/updates\n\
  \  method: get\n  operationId: src.handlersv2.workspace.get_workspace_updates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/workspaces/{workspace_id}/status\n  method: get\n  operationId: src.handlersv2.workspace.get_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/workspaces/{workspace_id}/reset\n  method: post\n  operationId: src.handlersv2.workspace.reset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n \
  \   escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /repos/{repo_id}/workspaces/{workspace_id}/forward\n  method: post\n  operationId: src.handlersv2.workspace.forward_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/workspaces/{workspace_id}/commit\n  method: post\n  operationId: src.handlersv2.workspace.commit_workspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/workspaces/{workspace_id}/preferences\n\
  \  method: get\n  operationId: src.handlersv2.workspace.get_preferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/workspaces/{workspace_id}/preferences\n  method: put\n  operationId: src.handlersv2.workspace.set_preferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/workspaces/{workspace_id}/other_statuses\n  method: get\n  operationId: src.handlersv2.workspace.get_other_statuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /repos/{repo_id}/branches\n  method: post\n  operationId: src.handlersv2.branch.post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/branches\n  method: get\n  operationId: src.handlersv2.branch.list_all\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/branches/{branch_id}\n  method: patch\n  operationId: src.handlersv2.branch.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/branches/{branch_id}\n  method: get\n  operationId: src.handlersv2.branch.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/branches/{branch_id}\n  method: delete\n  operationId: src.handlersv2.branch.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/tags\n  method: get\n  operationId: src.handlersv2.tag.list_all\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/tags\n  method: post\n  operationId: src.handlersv2.tag.post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/tags/{tag_id}\n  method: get\n  operationId: src.handlersv2.tag.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/tags/{tag_id}\n  method: patch\n  operationId: src.handlersv2.tag.patch\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/tags/{tag_id}\n  method: delete\n  operationId: src.handlersv2.tag.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/shelves\n  method: get\n  operationId: src.handlersv2.shelf.list_all\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/shelves\n  method: post\n\
  \  operationId: src.handlersv2.shelf.post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/shelves/{shelf_id}\n  method: get\n  operationId: src.handlersv2.shelf.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/shelves/{shelf_id}\n  method: delete\n  operationId: src.handlersv2.shelf.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/shelves/{shelf_id}/apply\n  method: post\n  operationId: src.handlersv2.shelf.apply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/read\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/trees/{ref_id}\n  method: get\n  operationId: src.handlersv2.tree.filetree\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/trees/{ref_id}/{path}\n  method: get\n  operationId: src.handlersv2.tree.filetree_under_path\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/files/history/{ref_id}/{path}\n  method: get\n  operationId: src.handlersv2.commit.get_object_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/files/{ref_id}/{path}\n  method: get\n  operationId: src.handlersv2.files.get_file_entry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/files/{ref_id}/{path}\n  method: post\n  operationId: src.handlersv2.files.create_or_update_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/files/{ref_id}/{path}\n  method: delete\n  operationId: src.handlersv2.files.delete_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/files/{ref_id}/{path}\n  method: patch\n  operationId: src.handlersv2.files.move_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /repos/{repo_id}/blobs/{ref_id}/{path}\n  method: get\n  operationId: src.handlersv2.files.get_blob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/blobs/download\n  method: get\n  operationId: src.handlersv2.files.download_blob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/blobs/upload\n  method: get\n  operationId: src.handlersv2.files.get_blob_upload_link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/merges/{merge_id}\n  method: get\n  operationId: src.handlersv2.merge.get_open_merge\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/merges/{merge_id}\n  method: post\n  operationId: src.handlersv2.merge.finalize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/merges/{merge_id}/close\n  method: post\n  operationId: src.handlersv2.merge.close_merge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /repos/{repo_id}/merges/{merge_id}/conflicts/{conflict_id}/accept\n  method: post\n  operationId: src.handlersv2.merge.accept_side\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/merges/{merge_id}/conflicts/{conflict_id}\n  method: post\n  operationId: src.handlersv2.merge.set_result\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/merges\n  method: get\n  operationId: src.handlersv2.merge.list_open_merges\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    - coreapi/write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/merges\n  method: post\n  operationId: src.handlersv2.merge.post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/revert\n  method: post\n  operationId: src.handlersv2.revert.revert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /repos/{repo_id}/collaborators\n  method: get\n  operationId: src.handlers.collaboration.list_collaborators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /repos/{repo_id}/collaborators/{user_id}\n  method: patch\n  operationId: src.handlers.collaboration.update_mode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/read\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/collaborators/{user_id}\n  method: delete\n  operationId: src.handlers.collaboration.revoke_access\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - coreapi/read\n\
  \    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /repos/{repo_id}/invites\n  method: put\n  operationId: src.handlersv2.invites.create_new\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/read\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/invites/{invite_id}\n  method: post\n  operationId: src.handlersv2.invites.resend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/read\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /repos/{repo_id}/invites/{invite_id}\n  method: delete\n  operationId: src.handlersv2.invites.revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - coreapi/read\n    - coreapi/write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /repos/{repo_id}/compare\n  method: get\n  operationId: src.handlersv2.tree.compare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debug/isalive\n  method: get\n  operationId: src.handlers.debug.is_alive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support/bundle/upload\n  method: get\n  operationId: src.handlers.support.get_support_bundle_upload_link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - coreapi/read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/ingest\n  method: post\n  operationId: src.handlers.analytics.ingest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - coreapi/read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/anonymous/ingest\n  method: post\n  operationId: src.handlers.analytics.ingest_anon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/github\n  method: post\n  operationId: src.handlers.integrations.github.handle_github_app_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/diversion/agentic-access/diversion-agentic-access.yml
summary_line: 72 operations · 38 acting · 3 human-in-the-loop
tags:
- Company
- Version Control
- Game Development
- Developer Tools
- Source Control
- Unreal Engine
- Unity
- Cloud
---
