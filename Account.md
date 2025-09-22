The `Account` interface contains all publicly accessible data about an account.

## Attributes

### aboutMe
Type: `string`

The content of the "About Me" section on the account's associated profile.

### country
Type: `string`

The country the owner of the account states they live in. This is not restricted to the country list used by Scratch today, because they used to allow any string to be entered as their country.

### id
Type: `number`

The ID of the account.

### joined
Type: `string`

The timestamp, in string form, of when the account was created. Example: `2007-03-05T00:00:00.000Z`

### scratchTeam
Type: `boolean`

`true` if the account is labelled as a Scratch Team member.

### whatImWorkingOn
Type: `string`

The content of the "What I'm Working On" section on the account's associated profile.

### username
Type: `string`

The username of the account.

## Methods

### getMessageCount
Returns: `Promise<number>`

Fetches the number of the account's unread messages. 
