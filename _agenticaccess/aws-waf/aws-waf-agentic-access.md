---
acting_count: 53
action_class_counts:
  acting: 53
  connected: 24
api_specs:
- filename: aws-waf-aws-wafv2-api-api-openapi.yml
  format: yaml
  label: AWS WAF AWS WAFV2 API
  slug: aws-waf-aws-wafv2-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-aws-wafv2-api-api-openapi.yml
- filename: aws-waf-ip-sets-api-openapi.yml
  format: yaml
  label: AWS WAF IP Sets API
  slug: aws-waf-ip-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-ip-sets-api-openapi.yml
- filename: aws-waf-rule-groups-api-openapi.yml
  format: yaml
  label: AWS WAF Rule Groups API
  slug: aws-waf-rule-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-rule-groups-api-openapi.yml
- filename: aws-waf-web-acls-api-openapi.yml
  format: yaml
  label: AWS WAF Web ACLs API
  slug: aws-waf-web-acls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-web-acls-api-openapi.yml
- filename: aws-waf-byte-match-set-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Byte Match Set API
  slug: aws-waf-byte-match-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-byte-match-set-api-openapi.yml
- filename: aws-waf-geo-match-set-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Geo Match Set API
  slug: aws-waf-geo-match-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-geo-match-set-api-openapi.yml
- filename: aws-waf-logging-configuration-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Logging Configuration API
  slug: aws-waf-logging-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-logging-configuration-api-openapi.yml
- filename: aws-waf-permission-policy-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Permission Policy API
  slug: aws-waf-permission-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-permission-policy-api-openapi.yml
- filename: aws-waf-rate-based-rule-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Rate Based Rule API
  slug: aws-waf-rate-based-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-rate-based-rule-api-openapi.yml
- filename: aws-waf-regex-match-set-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Regex Match Set API
  slug: aws-waf-regex-match-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-regex-match-set-api-openapi.yml
- filename: aws-waf-regex-pattern-set-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Regex Pattern Set API
  slug: aws-waf-regex-pattern-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-regex-pattern-set-api-openapi.yml
- filename: aws-waf-rule-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Rule API
  slug: aws-waf-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-rule-api-openapi.yml
- filename: aws-waf-size-constraint-set-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Size Constraint Set API
  slug: aws-waf-size-constraint-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-size-constraint-set-api-openapi.yml
- filename: aws-waf-sql-injection-match-set-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Sql Injection Match Set API
  slug: aws-waf-sql-injection-match-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-sql-injection-match-set-api-openapi.yml
- filename: aws-waf-xss-match-set-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Xss Match Set API
  slug: aws-waf-xss-match-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-xss-match-set-api-openapi.yml
- filename: aws-waf-api-key-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Api Key API
  slug: aws-waf-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-api-key-api-openapi.yml
- filename: aws-waf-operations-api-openapi.yml
  format: yaml
  label: AWS WAF Waf Operations API
  slug: aws-waf-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aws-waf/openapi/aws-waf-operations-api-openapi.yml
consequence_counts:
  read: 24
  write: 53
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AWS WAF Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 77
overview: 'AWS WAF exposes 77 API operations that an AI agent could call, of which 53 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 53 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AWS WAF
provider_slug: aws-waf
slug: aws-waf-agentic-access
source_filename: aws-waf-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/aws-waf-aws-wafv2-api-api-openapi.yml, openapi/aws-waf-byte-match-set-api-openapi.yml,\n  openapi/aws-waf-geo-match-set-api-openapi.yml, openapi/aws-waf-ip-sets-api-openapi.yml, openapi/aws-waf-logging-configuration-api-openapi.yml,\n  openapi/aws-waf-permission-policy-api-openapi.yml, openapi/aws-waf-rate-based-rule-api-openapi.yml,\n  openapi/aws-waf-regex-match-set-api-openapi.yml, openapi/aws-waf-regex-pattern-set-api-openapi.yml,\n  openapi/aws-waf-rule-api-openapi.yml, openapi/aws-waf-rule-groups-api-openapi.yml, openapi/aws-waf-size-constraint-set-api-openapi.yml,\n  openapi/aws-waf-sql-injection-match-set-api-openapi.yml, openapi/aws-waf-web-acls-api-openapi.yml,\n  openapi/aws-waf-xss-match-set-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience\
  \ per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 77\n  by_action_class:\n    acting: 53\n    connected: 24\n  by_consequence:\n    write: 53\n    read: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /#CreateWebACLMigrationStack\n  method: post\n  operationId: CreateWebACLMigrationStack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetChangeToken\n  method: post\n  operationId: GetChangeToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetChangeTokenStatus\n  method:\
  \ post\n  operationId: GetChangeTokenStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetRateBasedRuleManagedKeys\n  method: post\n  operationId: GetRateBasedRuleManagedKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetSampledRequests\n  method: post\n  operationId: GetSampledRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListActivatedRulesInRuleGroup\n  method: post\n  operationId: ListActivatedRulesInRuleGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /#ListSubscribedRuleGroups\n  method: post\n  operationId: ListSubscribedRuleGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateByteMatchSet\n  method: post\n  operationId: CreateByteMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteByteMatchSet\n  method: post\n  operationId: DeleteByteMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetByteMatchSet\n  method: post\n  operationId: GetByteMatchSet\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListByteMatchSets\n  method: post\n  operationId: ListByteMatchSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateByteMatchSet\n  method: post\n  operationId: UpdateByteMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateGeoMatchSet\n  method: post\n  operationId: CreateGeoMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteGeoMatchSet\n  method: post\n  operationId: DeleteGeoMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetGeoMatchSet\n  method: post\n  operationId: GetGeoMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListGeoMatchSets\n  method: post\n  operationId: ListGeoMatchSets\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateGeoMatchSet\n  method: post\n  operationId: UpdateGeoMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateIPSet\n  method: post\n  operationId: CreateIPSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteIPSet\n  method: post\n  operationId: DeleteIPSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetIPSet\n  method: post\n  operationId: GetIPSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListIPSets\n  method: post\n  operationId: ListIPSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateIPSet\n  method: post\n  operationId: UpdateIPSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteLoggingConfiguration\n  method: post\n  operationId: DeleteLoggingConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetLoggingConfiguration\n  method: post\n  operationId: GetLoggingConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListLoggingConfigurations\n  method: post\n  operationId: ListLoggingConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutLoggingConfiguration\n  method: post\n  operationId: PutLoggingConfiguration\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeletePermissionPolicy\n  method: post\n  operationId: DeletePermissionPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetPermissionPolicy\n  method: post\n  operationId: GetPermissionPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutPermissionPolicy\n  method: post\n  operationId: PutPermissionPolicy\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateRateBasedRule\n  method: post\n  operationId: CreateRateBasedRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteRateBasedRule\n  method: post\n  operationId: DeleteRateBasedRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetRateBasedRule\n  method: post\n  operationId:\
  \ GetRateBasedRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListRateBasedRules\n  method: post\n  operationId: ListRateBasedRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateRateBasedRule\n  method: post\n  operationId: UpdateRateBasedRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateRegexMatchSet\n  method: post\n  operationId: CreateRegexMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteRegexMatchSet\n  method: post\n  operationId: DeleteRegexMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetRegexMatchSet\n  method: post\n  operationId: GetRegexMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListRegexMatchSets\n  method: post\n  operationId: ListRegexMatchSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateRegexMatchSet\n  method: post\n  operationId: UpdateRegexMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateRegexPatternSet\n  method: post\n  operationId: CreateRegexPatternSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteRegexPatternSet\n  method: post\n  operationId: DeleteRegexPatternSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetRegexPatternSet\n  method: post\n  operationId: GetRegexPatternSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListRegexPatternSets\n  method: post\n  operationId: ListRegexPatternSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateRegexPatternSet\n  method: post\n  operationId: UpdateRegexPatternSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateRule\n  method: post\n  operationId: CreateRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteRule\n  method: post\n  operationId: DeleteRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetRule\n  method: post\n  operationId: GetRule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListRules\n\
  \  method: post\n  operationId: ListRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateRule\n  method: post\n  operationId: UpdateRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateRuleGroup\n  method: post\n  operationId: CreateRuleGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteRuleGroup\n  method: post\n  operationId: DeleteRuleGroup\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetRuleGroup\n  method: post\n  operationId: GetRuleGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListRuleGroups\n  method: post\n  operationId: ListRuleGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateRuleGroup\n  method: post\n  operationId: UpdateRuleGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /#CreateSizeConstraintSet\n  method: post\n  operationId: CreateSizeConstraintSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteSizeConstraintSet\n  method: post\n  operationId: DeleteSizeConstraintSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetSizeConstraintSet\n  method: post\n  operationId: GetSizeConstraintSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListSizeConstraintSets\n  method: post\n  operationId: ListSizeConstraintSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateSizeConstraintSet\n  method: post\n  operationId: UpdateSizeConstraintSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateSqlInjectionMatchSet\n  method: post\n  operationId: CreateSqlInjectionMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteSqlInjectionMatchSet\n  method: post\n  operationId: DeleteSqlInjectionMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetSqlInjectionMatchSet\n  method: post\n  operationId: GetSqlInjectionMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListSqlInjectionMatchSets\n  method: post\n  operationId: ListSqlInjectionMatchSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateSqlInjectionMatchSet\n  method: post\n  operationId: UpdateSqlInjectionMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateWebACL\n  method: post\n  operationId: CreateWebACL\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteWebACL\n  method: post\n  operationId: DeleteWebACL\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetWebACL\n  method: post\n  operationId: GetWebACL\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListWebACLs\n  method: post\n  operationId: ListWebACLs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateWebACL\n  method: post\n  operationId: UpdateWebACL\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateXssMatchSet\n  method: post\n  operationId: CreateXssMatchSet\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteXssMatchSet\n  method: post\n  operationId: DeleteXssMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetXssMatchSet\n  method: post\n  operationId: GetXssMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListXssMatchSets\n  method:\
  \ post\n  operationId: ListXssMatchSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateXssMatchSet\n  method: post\n  operationId: UpdateXssMatchSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/aws-waf/agentic-access/aws-waf-agentic-access.yml
summary_line: 77 operations · 53 acting
tags:
- Security
- Web Application Firewall
- DDoS Protection
- Bot Management
- Edge Security
- Cloud
- Amazon Web Services
---
