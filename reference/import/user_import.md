## Version

`v1.3.3-beta`


## User import Type

`object[]` ([ImportEntry](user_import-importentry))

## User import Examples

```yaml
- user_id: a9ae6bc8-d829-43de-b672-f50230833877
  emails:
    - address: test@example.com
      is_primary: true
      is_verified: true
    - address: test+1@example.com
      is_primary: false
      is_verified: false
  password: null
  otp_secret: null
  created_at: '2024-08-17T12:05:15.651387237Z'
  updated_at: '2024-08-17T12:05:15.651387237Z'
- user_id: 2f0649cf-c71e-48a5-92c3-210addb80281
  emails:
    - address: test2@example.com
      is_primary: true
      is_verified: true
    - address: test2+1@example.com
      is_primary: false
      is_verified: false
  password: null
  otp_secret: null
  created_at: '2024-08-17T12:05:15.651387237Z'
  updated_at: '2024-08-17T12:05:15.651387237Z'

```

```yaml
- emails: null
  username: example
  password:
    password: $2a$12$mFbud0mLsD/q.WG7/9pNQemlAHs3H4o8zAv44gsUF1v1awsdqTh7.
    created_at: '2024-08-17T12:05:15.651387237Z'
    updated_at: '2024-08-17T12:05:15.651387237Z'
  otp_secret: null

```
