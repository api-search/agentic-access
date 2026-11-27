---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 25
api_specs:
- filename: workday-recruiting-agentdefinition-api-openapi.yml
  format: yaml
  label: Workday Recruiting Agent Definition API
  slug: workday-recruiting-agentdefinition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-recruiting/openapi/workday-recruiting-agentdefinition-api-openapi.yml
- filename: workday-recruiting-applicants-api-openapi.yml
  format: yaml
  label: Workday Recruiting Applicants API
  slug: workday-recruiting-applicants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-recruiting/openapi/workday-recruiting-applicants-api-openapi.yml
- filename: workday-recruiting-background-checks-api-openapi.yml
  format: yaml
  label: Workday Recruiting Background Checks API
  slug: workday-recruiting-background-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-recruiting/openapi/workday-recruiting-background-checks-api-openapi.yml
- filename: workday-recruiting-candidates-api-openapi.yml
  format: yaml
  label: Workday Recruiting Candidates API
  slug: workday-recruiting-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-recruiting/openapi/workday-recruiting-candidates-api-openapi.yml
- filename: workday-recruiting-configuration-api-openapi.yml
  format: yaml
  label: Workday Recruiting Configuration API
  slug: workday-recruiting-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-recruiting/openapi/workday-recruiting-configuration-api-openapi.yml
- filename: workday-recruiting-evergreen-requisitions-api-openapi.yml
  format: yaml
  label: Workday Recruiting Evergreen Requisitions API
  slug: workday-recruiting-evergreen-requisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-recruiting/openapi/workday-recruiting-evergreen-requisitions-api-openapi.yml
- filename: workday-recruiting-interviews-api-openapi.yml
  format: yaml
  label: Workday Recruiting Interviews API
  slug: workday-recruiting-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-recruiting/openapi/workday-recruiting-interviews-api-openapi.yml
- filename: workday-recruiting-job-applications-api-openapi.yml
  format: yaml
  label: Workday Recruiting Job Applications API
  slug: workday-recruiting-job-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-recruiting/openapi/workday-recruiting-job-applications-api-openapi.yml
- filename: workday-recruiting-job-postings-api-openapi.yml
  format: yaml
  label: Workday Recruiting Job Postings API
  slug: workday-recruiting-job-postings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-recruiting/openapi/workday-recruiting-job-postings-api-openapi.yml
- filename: workday-recruiting-job-requisitions-api-openapi.yml
  format: yaml
  label: Workday Recruiting Job Requisitions API
  slug: workday-recruiting-job-requisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-recruiting/openapi/workday-recruiting-job-requisitions-api-openapi.yml
- filename: workday-recruiting-positions-api-openapi.yml
  format: yaml
  label: Workday Recruiting Positions API
  slug: workday-recruiting-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-recruiting/openapi/workday-recruiting-positions-api-openapi.yml
- filename: workday-recruiting-recruiting-agencies-api-openapi.yml
  format: yaml
  label: Workday Recruiting Agencies API
  slug: workday-recruiting-recruiting-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-recruiting/openapi/workday-recruiting-recruiting-agencies-api-openapi.yml
consequence_counts:
  read: 25
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Workday Recruiting Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 49
overview: 'Workday Recruiting exposes 49 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read and 24 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Workday Recruiting
provider_slug: workday-recruiting
slug: workday-recruiting-agentic-access
source_filename: workday-recruiting-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/workday-recruiting-agentdefinition-api-openapi.yml, openapi/workday-recruiting-applicants-api-openapi.yml,\n  openapi/workday-recruiting-background-checks-api-openapi.yml, openapi/workday-recruiting-candidates-api-openapi.yml,\n  openapi/workday-recruiting-configuration-api-openapi.yml, openapi/workday-recruiting-evergreen-requisitions-api-openapi.yml,\n  openapi/workday-recruiting-interviews-api-openapi.yml, openapi/workday-recruiting-job-applications-api-openapi.yml,\n  openapi/workday-recruiting-job-postings-api-openapi.yml, openapi/workday-recruiting-job-requisitions-api-openapi.yml,\n  openapi/workday-recruiting-positions-api-openapi.yml, openapi/workday-recruiting-recruiting-agencies-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment.\
  \ See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected: 25\n    acting: 24\n  by_consequence:\n    read: 25\n    write: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /agentDefinition\n  method: get\n  operationId: getAgentDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agentDefinition\n  method: post\n  operationId: postAgentDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applicants\n  method: get\n  operationId: listApplicants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /applicants/import\n  method: post\n  operationId: importApplicants\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /backgroundChecks\n  method: get\n  operationId: listBackgroundChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /backgroundChecks\n  method: post\n  operationId: submitBackgroundCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /backgroundCheckPackages\n  method: get\n  operationId:\
  \ listBackgroundCheckPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /candidates\n  method: get\n  operationId: listCandidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /candidates\n  method: post\n  operationId: createCandidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /candidates/{id}\n  method: get\n  operationId: getCandidate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /candidates/{id}\n  method: patch\n  operationId:\
  \ updateCandidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /candidates/{id}/attachments\n  method: get\n  operationId: listCandidateAttachments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /candidates/{id}/attachments\n  method: post\n  operationId: addCandidateAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /candidates/{id}/photo\n  method: get\n  operationId: getCandidatePhoto\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /candidates/{id}/photo\n  method: put\n  operationId: updateCandidatePhoto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /candidates/{id}/assess\n  method: post\n  operationId: assessCandidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /candidates/{id}/refer\n  method: post\n  operationId: referCandidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobPostingSites\n  method: get\n  operationId: listJobPostingSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /questionnaires\n  method: get\n  operationId: listQuestionnaires\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /veteranStatuses\n  method: get\n  operationId: listVeteranStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evergreenRequisitions\n  method: get\n  operationId: listEvergreenRequisitions\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evergreenRequisitions\n  method: post\n  operationId: createEvergreenRequisition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evergreenRequisitions/{id}\n  method: get\n  operationId: getEvergreenRequisition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evergreenRequisitions/{id}/close\n  method: post\n  operationId: closeEvergreenRequisition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /interviews\n  method: get\n  operationId: listInterviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interviews\n  method: post\n  operationId: scheduleInterview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /interviews/{id}\n  method: get\n  operationId: getInterview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interviews/{id}/feedback\n  method: get\n  operationId: listInterviewFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interviews/{id}/feedback\n  method: post\n  operationId: submitInterviewFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobApplications\n  method: get\n  operationId: listJobApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobApplications/{id}\n  method: get\n  operationId: getJobApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobApplications/{id}/move\n  method: post\n  operationId: moveCandidateStage\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobApplications/{id}/offer\n  method: post\n  operationId: initiateOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobPostings\n  method: get\n  operationId: listJobPostings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobPostings/{id}\n  method: get\n  operationId: getJobPosting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobPostings/{id}\n  method: patch\n  operationId: updateJobPosting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobPostings/{id}/post\n  method: post\n  operationId: postJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobPostings/{id}/unpost\n  method: post\n  operationId: unpostJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobRequisitions\n  method: get\n  operationId: listJobRequisitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobRequisitions\n  method: post\n  operationId: createJobRequisition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobRequisitions/{id}\n  method: get\n  operationId: getJobRequisition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobRequisitions/{id}\n  method: patch\n  operationId: editJobRequisition\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobRequisitions/{id}/close\n  method: post\n  operationId: closeJobRequisition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobRequisitions/{id}/freeze\n  method: post\n  operationId: manageJobRequisitionFreeze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /positions\n  method: get\n  operationId: listPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /positions\n  method: post\n  operationId: createPosition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recruitingAgencies\n  method: get\n  operationId: listRecruitingAgencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recruitingAgencies/{id}\n  method: get\n  operationId: getRecruitingAgency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /recruitingAgencies/{id}/candidates\n  method: post\n  operationId: submitAgencyCandidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/workday-recruiting/agentic-access/workday-recruiting-agentic-access.yml
summary_line: 49 operations · 24 acting
tags:
- HCM
- Human Resources
- Recruiting
- Software-as-a-Service
- Talent Acquisition
---
