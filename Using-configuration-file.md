The Hanko backend can be configured using a `.yaml` configuration file. 

The full default configuration file is shown below. It contains all available configuration options with their default values. For detailed descriptions of each option, see the [reference](./config).

```yaml
account:
  allow_deletion: false
  allow_signup: true
audit_log:
  console_output:
    enabled: true
    output: stdout
  mask: true
  retention: 720h
  storage:
    enabled: false
cors:
  allow_origins:
    - http://localhost:8888
  unsafe_wildcard_origin_allowed: false
database:
  conn_max_idletime: 5m
  conn_max_lifetime: 1h
  database: hanko
  dialect: postgres
  host: localhost
  idle_pool: 0
  password: hanko
  pool: 5
  port: "5432"
  url: ""
  user: hanko
debug: false
default_email_delivery:
  enabled: false
  from_address: ""
  from_name: ""
  smtp:
    host: ""
    password: ""
    port: ""
    user: ""
email:
  acquire_on_login: true
  acquire_on_registration: true
  enabled: true
  limit: 5
  max_length: 120
  optional: false
  passcode_charset: numeric
  passcode_ttl: 300
  require_verification: true
  use_as_login_identifier: true
  use_for_authentication: true
email_delivery:
  enabled: true
  from_address: noreply@hanko.io
  from_name: Hanko
  smtp:
    host: localhost
    password: ""
    port: "465"
    user: ""
flow_locker:
  enabled: true
  redis_config: null
  store: in_memory
  ttl: 0s
log:
  log_health_and_metrics: false
mfa:
  acquire_on_login: false
  acquire_on_registration: true
  device_trust_cookie_name: hanko-device-token
  device_trust_duration: 720h
  device_trust_max_users_per_device: 20
  device_trust_policy: prompt
  enabled: true
  optional: true
  security_keys:
    attestation_preference: direct
    authenticator_attachment: cross-platform
    enabled: true
    limit: 10
    user_verification: discouraged
  totp:
    enabled: true
multi_tenancy:
  enabled: false
passkey:
  acquire_on_login: always
  acquire_on_registration: always
  attestation_preference: direct
  enabled: true
  limit: 10
  optional: true
  user_verification: preferred
password:
  acquire_on_login: never
  acquire_on_registration: always
  enabled: true
  min_length: 8
  optional: false
  recovery: true
privacy:
  only_show_actual_login_methods: false
  show_account_existence_hints: false
rate_limiter:
  enabled: true
  otp_limits:
    interval: 1m
    tokens: 3
  passcode_limits:
    interval: 1m
    tokens: 3
  password_limits:
    interval: 1m
    tokens: 5
  redis_config: null
  store: in_memory
  token_limits:
    interval: 1m
    tokens: 3
saml:
  allowed_redirect_urls: []
  audience_uri: ""
  default_redirect_url: ""
  enabled: false
  endpoint_url: ""
  identity_providers: []
  options:
    allow_missing_attributes: false
    force_login: false
    sign_authn_requests: false
    skip_signature_validation: false
    validate_encryption_cert: false
secret_keys:
  - abcedfghijklmnopqrstuvwxyz
secrets:
  key_management:
    key_id: ""
    region: ""
    type: local
  keys: []
security_notifications:
  notifications:
    email_create:
      enabled: true
    email_delete:
      enabled: true
    mfa_create:
      enabled: true
    mfa_delete:
      enabled: true
    passkey_create:
      enabled: true
    password_update:
      enabled: true
    primary_email_update:
      enabled: true
server:
  admin:
    address: ":8001"
  management:
    address: ":8002"
  public:
    address: ":8000"
service:
  name: Hanko Authentication Service
session:
  acquire_ip_address: true
  acquire_user_agent: true
  allow_revocation: true
  audience: []
  cookie:
    domain: ""
    http_only: true
    name: ""
    retention: persistent
    same_site: strict
    secure: true
  enable_auth_token_header: false
  idle_timeout: "0m"
  issuer: ""
  jwt_template: null
  lifespan: 12h
  limit: 5
  show_on_profile: true
third_party:
  allowed_redirect_urls: []
  custom_providers: {}
  default_redirect_url: ""
  error_redirect_url: ""
  providers:
    apple:
      allow_linking: true
      client_id: ""
      enabled: false
      prompt: ""
      secret: ""
    discord:
      allow_linking: true
      client_id: ""
      enabled: false
      prompt: ""
      secret: ""
    facebook:
      allow_linking: true
      client_id: ""
      enabled: false
      prompt: ""
      secret: ""
    github:
      allow_linking: true
      client_id: ""
      enabled: false
      prompt: ""
      secret: ""
    google:
      allow_linking: true
      client_id: ""
      enabled: false
      prompt: ""
      secret: ""
    linkedin:
      allow_linking: true
      client_id: ""
      enabled: false
      prompt: ""
      secret: ""
    microsoft:
      allow_linking: true
      client_id: ""
      enabled: false
      prompt: ""
      secret: ""
  redirect_url: ""
username:
  acquire_on_login: true
  acquire_on_registration: true
  enabled: false
  max_length: 32
  min_length: 3
  optional: true
  use_as_login_identifier: true
webauthn:
  relying_party:
    display_name: Hanko Authentication Service
    icon: ""
    id: localhost
    origins:
      - http://localhost:8888
  timeouts:
    login: 600000
    registration: 600000
webhooks:
  allow_time_expiration: false
  enabled: false
  hooks: []
```

