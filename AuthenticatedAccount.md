The `AuthenicatedAccount` interface extends the [[Account]] interface. It contains all accessible account data, such as the account's email address.

## Attributes

### banned
Type: `boolean`

`true` if the account is banned.

### birthMonth
Type: `number`

The birth month of the owner of the account.

### birthYear
Type: `number`

The birth year of the owner of the account.

### confirmEmailBanner
Type: `boolean`

`true` if the Scratch website should display a banner telling you to confirm your email.

### email
Type: `string`

The email address associated with the account.

### emailVerified
Type: `boolean`

`true` if the email associated with the account has been verified.

### gender
Type: `string`

The gender of the owner of the account. This can be any string, but the most common answers are:
- `female`
- `male`
- `non-binary`
- `(Prefer not to say)`

### invited
Type: `boolean`

`true` if the owner of the account was invited.

### mustResetPassword
Type: `boolean`

`true` if the owner of the account must reset their password.

### mustCompleteRegistration
Type: `boolean`

`true` if the owner of the account must complete the registration process.

### newScratcher
Type: `boolean`

`true` if the account is labelled as a New Scratcher.

### profileCommentsEnabled
Type: `boolean`

`true` if the account's profile commands are enabled.

### scratcher
Type: `boolean`

`true` if the account is labelled as a Scratcher.

### shouldUseVpn
Type: `boolean`

`true` if the account should use a VPN.

### student
Type: `boolean`

`true` if the account is labelled as a Student.

### showWelcome
Type: `boolean`

`true` if the welcome screen should be shown.

### teacher
Type: `boolean`

`true` if the account is labelled as a Teacher.

### teacherInvitee
Type: `boolean`

`true` if the owner of the account was invited by a Teacher.

### token
Type: `string`

The session token.

### unsupportedBrowserBanner
Type: `boolean`

`true` if the "Unsupported browser" banner should be shown.

### withParentEmail
Type: `boolean`

`true` if the account is associated with a parent's email.

## Methods

### getMessages
Returns: `Promise<Message[]>`

[[Message]]

Fetches the account's messages.

#### Arguments
1. *No arguments*
2. `from: number, to: number`
