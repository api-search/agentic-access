---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 70
api_specs:
- filename: clever-events-api-openapi.yml
  format: yaml
  label: Clever Events API
  slug: clever-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-events-api-openapi.yml
- filename: clever-assignments-api-openapi.yml
  format: yaml
  label: Clever Assignments API
  slug: clever-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-assignments-api-openapi.yml
- filename: clever-districts-api-openapi.yml
  format: yaml
  label: Clever Districts API
  slug: clever-districts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-districts-api-openapi.yml
- filename: clever-schools-api-openapi.yml
  format: yaml
  label: Clever Schools API
  slug: clever-schools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-schools-api-openapi.yml
- filename: clever-sections-api-openapi.yml
  format: yaml
  label: Clever Sections API
  slug: clever-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-sections-api-openapi.yml
- filename: clever-submissions-api-openapi.yml
  format: yaml
  label: Clever Submissions API
  slug: clever-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-submissions-api-openapi.yml
- filename: clever-contacts-api-openapi.yml
  format: yaml
  label: Clever Contacts API
  slug: clever-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-contacts-api-openapi.yml
- filename: clever-district-admins-api-openapi.yml
  format: yaml
  label: Clever District Admins API
  slug: clever-district-admins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-district-admins-api-openapi.yml
- filename: clever-school-admins-api-openapi.yml
  format: yaml
  label: Clever School Admins API
  slug: clever-school-admins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-school-admins-api-openapi.yml
- filename: clever-students-api-openapi.yml
  format: yaml
  label: Clever Students API
  slug: clever-students-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-students-api-openapi.yml
- filename: clever-teachers-api-openapi.yml
  format: yaml
  label: Clever Teachers API
  slug: clever-teachers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clever/openapi/clever-teachers-api-openapi.yml
consequence_counts:
  read: 70
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Clever Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 74
overview: 'Clever exposes 74 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 70 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Clever
provider_slug: clever
slug: clever-agentic-access
source_filename: clever-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/clever-assignments-api-openapi.yml, openapi/clever-contacts-api-openapi.yml,\n  openapi/clever-courses-api-openapi.yml, openapi/clever-district-admins-api-openapi.yml, openapi/clever-districts-api-openapi.yml,\n  openapi/clever-events-api-openapi.yml, openapi/clever-resources-api-openapi.yml, openapi/clever-school-admins-api-openapi.yml,\n  openapi/clever-schools-api-openapi.yml, openapi/clever-sections-api-openapi.yml, openapi/clever-students-api-openapi.yml,\n  openapi/clever-submissions-api-openapi.yml, openapi/clever-teachers-api-openapi.yml, openapi/clever-terms-api-openapi.yml,\n  openapi/clever-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 74\n  by_action_class:\n\
  \    acting: 4\n    connected: 70\n  by_consequence:\n    write: 4\n    read: 70\n  human_in_the_loop_required: 0\noperations:\n- path: /sections/{section_id}/assignments\n  method: post\n  operationId: createAssignmentForSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sections/{section_id}/assignments/{assignment_id}\n  method: delete\n  operationId: deleteAssignmentForSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sections/{section_id}/assignments/{assignment_id}\n  method: get\n  operationId: getAssignmentForSection\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sections/{section_id}/assignments/{assignment_id}\n  method: patch\n  operationId: updateAssignmentForSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sections/{section_id}/assignments/{assignment_id}/submissions\n  method: get\n  operationId: getSubmissionsForAssignment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: get\n  operationId: getContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /contacts/{id}\n  method: get\n  operationId: getContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{id}/district\n  method: get\n  operationId: getDistrictForStudentContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{id}/student\n  method: get\n  operationId: getStudentForContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /courses\n  method: get\n  operationId: getCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /courses/{id}\n  method: get\n  operationId: getCourse\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /courses/{id}/district\n  method: get\n  operationId: getDistrictForCourse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /courses/{id}/resources\n  method: get\n  operationId: getResourcesForCourse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /courses/{id}/schools\n  method: get\n  operationId: getSchoolsForCourse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /courses/{id}/sections\n  method: get\n  operationId: getSectionsForCourse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /district_admins\n  method: get\n  operationId: getDistrictAdmins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /district_admins/{id}\n  method: get\n  operationId: getDistrictAdmin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /districts\n  method: get\n  operationId: getDistricts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /districts/{id}\n  method: get\n  operationId: getDistrict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{id}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resources\n  method: get\n  operationId: getResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resources/{id}\n  method: get\n  operationId: getResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resources/{id}/courses\n  method: get\n  operationId: getCoursesForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resources/{id}/sections\n\
  \  method: get\n  operationId: getSectionsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resources/{id}/users\n  method: get\n  operationId: getUsersForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /school_admins\n  method: get\n  operationId: getSchoolAdmins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /school_admins/{id}\n  method: get\n  operationId: getSchoolAdmin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /school_admins/{id}/schools\n  method: get\n  operationId: getSchoolsForSchoolAdmin\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools\n  method: get\n  operationId: getSchools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/{id}\n  method: get\n  operationId: getSchool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/{id}/courses\n  method: get\n  operationId: getCoursesForSchool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/{id}/district\n  method: get\n  operationId: getDistrictForSchool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/{id}/sections\n\
  \  method: get\n  operationId: getSectionsForSchool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/{id}/terms\n  method: get\n  operationId: getTermsForSchool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schools/{id}/users\n  method: get\n  operationId: getUsersForSchool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sections\n  method: get\n  operationId: getSections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sections/{id}\n  method: get\n  operationId: getSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sections/{id}/course\n  method: get\n  operationId: getCourseForSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sections/{id}/district\n  method: get\n  operationId: getDistrictForSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sections/{id}/resources\n  method: get\n  operationId: getResourcesForSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sections/{id}/school\n  method: get\n  operationId: getSchoolForSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sections/{id}/term\n\
  \  method: get\n  operationId: getTermForSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sections/{id}/users\n  method: get\n  operationId: getUsersForSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /students\n  method: get\n  operationId: getStudents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /students/{id}\n  method: get\n  operationId: getStudent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /students/{id}/contacts\n  method: get\n  operationId: getContactsForStudent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /students/{id}/district\n  method: get\n  operationId: getDistrictForStudent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /students/{id}/school\n  method: get\n  operationId: getSchoolForStudent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /students/{id}/sections\n  method: get\n  operationId: getSectionsForStudent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /students/{id}/teachers\n  method: get\n  operationId: getTeachersForStudent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /sections/{section_id}/assignments/{assignment_id}/submissions/{user_id}\n  method: get\n  operationId: getSubmissionForAssignment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sections/{section_id}/assignments/{assignment_id}/submissions/{user_id}\n  method: patch\n  operationId: updateSubmissionForAssignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teachers\n  method: get\n  operationId: getTeachers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teachers/{id}\n  method: get\n  operationId: getTeacher\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teachers/{id}/district\n  method: get\n  operationId: getDistrictForTeacher\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teachers/{id}/grade_levels\n  method: get\n  operationId: getGradeLevelsForTeacher\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teachers/{id}/school\n  method: get\n  operationId: getSchoolForTeacher\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teachers/{id}/sections\n  method: get\n  operationId: getSectionsForTeacher\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /teachers/{id}/students\n  method: get\n  operationId: getStudentsForTeacher\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms\n  method: get\n  operationId: getTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms/{id}\n  method: get\n  operationId: getTerm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms/{id}/district\n  method: get\n  operationId: getDistrictForTerm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms/{id}/schools\n  method: get\n  operationId: getSchoolsForTerm\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terms/{id}/sections\n  method: get\n  operationId: getSectionsForTerm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: getUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/district\n  method: get\n  operationId: getDistrictForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/mycontacts\n\
  \  method: get\n  operationId: getContactsForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/mystudents\n  method: get\n  operationId: getStudentsForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/myteachers\n  method: get\n  operationId: getTeachersForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/resources\n  method: get\n  operationId: getResourcesForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/schools\n  method: get\n  operationId: getSchoolsForUser\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}/sections\n  method: get\n  operationId: getSectionsForUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/clever/agentic-access/clever-agentic-access.yml
summary_line: 74 operations · 4 acting
tags:
- Education
- K-12
- EdTech
- SSO
- Rostering
- Identity
- Student Data
- LMS
- SIS
- Identity Federation
---
