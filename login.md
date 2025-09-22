The `login` method logs the user in to Scratch using the provided credentials. Returns a [[Session]] wrapped in a Promise. The Promise will be rejected if incorrect credentials are provided.

## Usage
```ts
login(username: string, password: string): Promise<Session>
```

## Parameters
`username`: The username of the account to log into.<br>
`password`: The password of the account to log into.