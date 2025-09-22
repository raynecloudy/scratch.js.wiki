The `Session` class stores sensitive data required to perform actions that require authentication.

## Constructor
```ts
new Session(csrfToken: string, sessionId: string, token: string)
```

## Attributes
### csrfToken
Type: `string`

The Cross Site Request Forgery token.

### sessionId
Type: `string`

The ID of the session.

### token
Type: `string`

The session token. Referred to as `xToken` or similar in libraries like Scratchattach.

## Methods
### fetch
Returns: `Promise<AuthenticatedAccount>`

[[AuthenticatedAccount]]

Fetches the account associated with the session ID.

### logout
Returns: `Promise<void>`

After calling, the CSRF token and session ID will become invalid and will be set to `""`.
