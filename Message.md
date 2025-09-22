The `Message` interface represents a message on the Messages page of Scratch.

## Attributes

### actor
Type: `Object`

Contains data about the account that triggered the message.

#### Attributes

##### id
Type: `number`

The ID of the account that triggered the message.

##### username
Type: `string`

The username of the account that triggered the message.

#### Methods

##### fetch
Returns: `Promise<Account>`

Fetch all public data pertaining to the account that triggered the message.

### id
Type: `number`

The ID of the message.

### timestamp
Type: `string`

The timestamp, in string form, of when the message was created. Example: `2007-03-05T00:00:00.000Z`

## Methods

### isBecomeStudioOwnerMessage
Returns: `boolean` `this is BecomeStudioOwnerMessage`

[[BecomeStudioOwnerMessage]]

Checks if the message is notifying the owner of the account that they are becoming the new owner of a studio.

### isCommentMessage
Returns: `boolean` `this is CommentMessage`

[[CommentMessage]]

Checks if the message is notifying the account of a new comment on a project.

### isCuratorInviteMessage
Returns: `boolean` `this is CuratorInviteMessage`

[[CuratorInviteMessage]]

Checks if the message is notifying the account of an invite to curate a studio.

### isFavoriteMessage
Returns: `boolean` `this is FavoriteMessage`

[[FavoriteMessage]]

Checks if the message is notifying the account of a new favorite on a project.

### isFollowMessage
Returns: `boolean` `this is FollowMessage`

[[FollowMessage]]

Checks if the message is notifying the account of a new follower.

### isForumTopicActivityMessage
Returns: `boolean` `this is ForumTopicActivityMessage`

[[ForumTopicActivityMessage]]

Checks if the message is notifying the account of activity in a forum topic they follow.

### isLoveMessage
Returns: `boolean` `this is LoveMessage`

[[LoveMessage]]

Checks if the message is notifying the account of a new love on a project.

### isRemixMessage
Returns: `boolean` `this is RemixMessage`

[[RemixMessage]]

Checks if the message is notifying the account of a new remix of a project.

### isStudioActivityMessage
Returns: `boolean` `this is StudioActivityMessage`

[[StudioActivityMessage]]

Checks if the message is notifying the account of new activity in a studio they curate.

### isWelcomeMessage
Returns: `boolean` `this is WelcomeMessage`

[[WelcomeMessage]]

Checks if the message is welcoming the account to Scratch.
