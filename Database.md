It is very quick and easy to connect to a database with silicon. All you need to do is call the `init` method on
`SiDatabase`. You can pass in a config object which follows the types:
```typescript
type SiDatabaseConstructor = {
    address: string,
    database: string;
    verbose?: boolean;
};
```
Provide the address and database name. Optionally you can also set a `verbose` mode. If verbose mode is set to `true`
everything that silicon does will be logged into the console and the objects themselves through encoding cycles will 
also be logged.

### Connecting Database
```typescript
await SiDatabase.init({
    address: "mongodb://localhost:27017",
    database: "silicon",
    verbose: true
});
```