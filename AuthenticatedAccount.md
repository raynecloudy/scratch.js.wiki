The `AuthenicatedAccount` interface extends the [[Account]] interface. It contains all accessible account data, such as the account's email address.

## Attributes

### aboutMe
Type: `string`

The content of the "About Me" section on the account's associated profile.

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

### country
Type: `string`

The country the owner of the account states they live in. This is not restricted to the country list used by Scratch today, because they used to allow any string to be entered as their country.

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

### id
Type: `number`

The ID of the account.

### invited
Type: `boolean`

`true` if the owner of the account was invited.

### joined
Type: `string`

The timestamp, in string form, of when the account was created. Example: `2007-03-05T00:00:00.000Z`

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

### scratchTeam
Type: `boolean`

`true` if the account is labelled as a Scratch Team member.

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

### whatImWorkingOn
Type: `string`

The content of the "What I'm Working On" section on the account's associated profile.

### withParentEmail
Type: `boolean`

`true` if the account is associated with a parent's email.

### username
Type: `string`

The username of the account.

## Methods

### getMessages
Returns: `Promise<Message[]>`

[[Message]]

Fetches the account's messages.

#### Arguments
1. *No arguments*
2. `from: number, to: number`

### getMessageCount
Returns: `Promise<number>`

Fetches the number of the account's unread messages. 
