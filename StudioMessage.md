The `StudioMessage` interface extends the [[Message]] interface. It refers to any message pertaining to a studio.

## Attributes

### studio
Type: `Object`

Contains data about the studio mentioned in the message.

#### Atrributes

##### id
Type: `number`

The ID of the studio.

##### title
Type: `string`

The title, or name, of the studio.

#### Methods

##### fetch
Returns: `Promise<Studio>`

[[Studio]]

Fetches all accessible data about a studio.
