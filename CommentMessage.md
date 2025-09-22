The `CommentMessage` interface extends the [[StudioMessage]] interface.

## Attributes

### comment
Type: `Object`

Provides data about the comment mentioned in the message.

#### Attributes

##### content
Type: `string`

The raw content of the message.

##### id
Type: `number`

The ID of the comment.

##### location
Type: `Object`

Provides data about where the comment was posted.

###### Attributes

**id**

Type: `number`

The ID of where the comment was posted.

**title**

Type: `string`

The title, or name, of where the comment was posted.

**type**

Type: `CommentLocation`

[[CommentLocation]]

The type of area the comment was posted in.

###### Methods

**fetch**

Returns: `Promise<T>`<br>
Generics: `fetch<T extends Account | Project | Studio>`

[[Account]] [[Project]] [[Studio]]

Fetches all data about where the comment was posted.

##### repliedTo
Type: `string | null`

The ID of the user the commenter replied to.
