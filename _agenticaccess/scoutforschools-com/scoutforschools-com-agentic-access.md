---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 29
api_specs:
- filename: scoutforschools-com-access-tokens-api-openapi.yml
  format: yaml
  label: Scout Access tokens API
  slug: scoutforschools-com-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-access-tokens-api-openapi.yml
- filename: scoutforschools-com-attendance-api-openapi.yml
  format: yaml
  label: Scout Attendance API
  slug: scoutforschools-com-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-attendance-api-openapi.yml
- filename: scoutforschools-com-enrollment-invitations-api-openapi.yml
  format: yaml
  label: Scout Enrollment invitations API
  slug: scoutforschools-com-enrollment-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-enrollment-invitations-api-openapi.yml
- filename: scoutforschools-com-enrollment-submissions-api-openapi.yml
  format: yaml
  label: Scout Enrollment submissions API
  slug: scoutforschools-com-enrollment-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-enrollment-submissions-api-openapi.yml
- filename: scoutforschools-com-master-agreements-api-openapi.yml
  format: yaml
  label: Scout Master agreements API
  slug: scoutforschools-com-master-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-master-agreements-api-openapi.yml
- filename: scoutforschools-com-oneroster-1-1-api-openapi.yml
  format: yaml
  label: Scout OneRoster 1.1 API
  slug: scoutforschools-com-oneroster-1-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-oneroster-1-1-api-openapi.yml
- filename: scoutforschools-com-oneroster-1-2-api-openapi.yml
  format: yaml
  label: Scout OneRoster 1.2 API
  slug: scoutforschools-com-oneroster-1-2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-oneroster-1-2-api-openapi.yml
- filename: scoutforschools-com-staff-associations-api-openapi.yml
  format: yaml
  label: Scout Staff associations API
  slug: scoutforschools-com-staff-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-staff-associations-api-openapi.yml
consequence_counts:
  physical: 1
  read: 29
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Scout Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /enrollment/invitations
operation_count: 42
overview: 'Scout exposes 42 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 12 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Scout
provider_slug: scoutforschools-com
slug: scoutforschools-com-agentic-access
source_filename: scoutforschools-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/scoutforschools-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    acting: 13\n    connected: 29\n  by_consequence:\n    write: 12\n    read: 29\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /oauth/token\n  method: post\n  operationId: oauth20TokenEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ims/oneroster/v1p1/token\n  method: post\n  operationId: oneroster11TokenEndpoint\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ims/oneroster/v1p2/token\n  method: post\n  operationId: oneroster12TokenEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attendance/daily\n  method: post\n  operationId: recordAStudentDailyAttendance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /attendance/daily\n  method: get\n  operationId: listDailyAttendanceForASchool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /attendance/daily/bulk\n  method: post\n  operationId: recordDailyAttendanceForManyStudents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /students/{studentId}/attendance\n  method: get\n  operationId: getAStudentDailyAttendance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enrollment/invitations\n  method: get\n  operationId: getEnrollmentInvitations\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enrollment/invitations\n  method: post\n  operationId: sendEnrollmentInvitationViaEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enrollment/submissions\n  method: post\n  operationId: createAnEnrollmentSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enrollment/submissions/options\n  method: get\n  operationId: listSubmissionOptions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enrollment/submissions/{enrollmentRecordId}\n  method: get\n  operationId: getAnEnrollmentSubmissionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enrollment/submissions/{enrollmentRecordId}\n  method: put\n  operationId: updateAnEnrollmentSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enrollment/submissions/{enrollmentRecordId}/documents\n  method: post\n  operationId: uploadSubmissionDocuments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enrollment/submissions/{enrollmentRecordId}/documents/{documentType}\n  method: delete\n  operationId: removeADocumentTypeFilesFromASubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enrollment/submissions/{enrollmentRecordId}/finalize\n  method: post\n  operationId: finalizeAnEnrollmentSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /student/{studentId}/master-agreements/upload\n  method: post\n  operationId: uploadAMasterAgreementPDFForAStudent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /student/{studentId}/staff-associations\n  method: post\n  operationId: assignAStaffMemberToAStudent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ims/oneroster/v1p1/academicSessions\n  method: get\n  operationId: onerosterV1p1GetAcademicSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p1/classes\n  method: get\n  operationId: onerosterV1p1GetClasses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p1/courses\n  method: get\n  operationId: onerosterV1p1GetCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p1/enrollments\n  method: get\n  operationId: onerosterV1p1GetEnrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p1/orgs\n  method: get\n  operationId: onerosterV1p1GetOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /ims/oneroster/v1p1/demographics\n  method: get\n  operationId: onerosterV1p1GetDemographics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p1/schools\n  method: get\n  operationId: onerosterV1p1GetSchools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p1/students\n  method: get\n  operationId: onerosterV1p1GetStudents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p1/teachers\n  method: get\n  operationId: onerosterV1p1GetTeachers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p1/parents\n\
  \  method: get\n  operationId: onerosterV1p1GetParents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p1/users\n  method: get\n  operationId: onerosterV1p1GetUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p1/terms\n  method: get\n  operationId: onerosterV1p1GetTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p2/academicSessions\n  method: get\n  operationId: onerosterV1p2GetAcademicSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p2/classes\n  method: get\n  operationId: onerosterV1p2GetClasses\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p2/courses\n  method: get\n  operationId: onerosterV1p2GetCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p2/enrollments\n  method: get\n  operationId: onerosterV1p2GetEnrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p2/orgs\n  method: get\n  operationId: onerosterV1p2GetOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p2/demographics\n  method: get\n  operationId: onerosterV1p2GetDemographics\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p2/schools\n  method: get\n  operationId: onerosterV1p2GetSchools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p2/students\n  method: get\n  operationId: onerosterV1p2GetStudents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p2/teachers\n  method: get\n  operationId: onerosterV1p2GetTeachers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p2/parents\n  method: get\n  operationId: onerosterV1p2GetParents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p2/users\n  method: get\n  operationId: onerosterV1p2GetUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ims/oneroster/v1p2/terms\n  method: get\n  operationId: onerosterV1p2GetTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scoutforschools-com/agentic-access/scoutforschools-com-agentic-access.yml
summary_line: 42 operations · 13 acting
tags:
- Company
- Education
- K-12
- Student Information System
- OneRoster
- Rostering
- Enrollment
- Attendance
---
