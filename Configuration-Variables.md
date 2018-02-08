## Auth
- `provider: string` Passport name for the authentication strategy you want Eta to use. Per-host.

## AWS
AWS variables are not used by default - they're provided to give modules a global context for AWS access. All per-host.
- `accessKeyId: string` AWS access key ID
- `secretAccessKey: string` AWS secret access key
- `region: string` AWS region (_us-east-1_, etc)
- `bucketName: string` Default S3 bucket name

## Dev
- Dev mode enables several features, such as:
  - Live template (Pug) reloading (`express.disable("view cache")`)
  - Pretty output for rendered Pug (`express.locals.pretty = true`)
  - Live controller reloading (normally, controller changes require a server restart)
  - No caching for static files (normally, cache headers are sent with static files)
  - No caching for static file locations (normally, adding or removing static files requires a server restart)
- `enable: boolean` Whether or not to enable development mode. Server-wide.

## HTTP
- `host: string` Automatically set. Per-host.
- `port: number` Port to listen on for HTTP connections. Server-wide.

## HTTPS
All server-wide.
- `enable: boolean` Whether or not to start an HTTPS server alongside the HTTP server. If true, the `publicKey`, `privateKey`, and `port` variables should also be set.
- `chainKey: string` The path of the SSL certificate authority (chain) file.
- `publicKey: string` The path of the SSL public certificate file
- `privateKey: string` The path of the SSL private key file
- `port: number` Port to listen on for HTTPS connections.
- `realPort: number` The port that the HTTPS server is publicly available at. This is the port that the HTTP server redirects to.

## Logger
All server-wide.
- `logDatabaseQueries: boolean` If true, all database queries are logged to console and file. Default false.
- `outputToConsole: boolean` If true, all logging calls will also output to console. Default true.

## Server
- `timezone: string` The timezone that should be used by Eta. Server-wide.

## Session
All server-wide.
- `host: string` Hostname for the Redis server.
- `port: number` Port for the Redis server.
- `secret: string` Unique string (usually random) to help encode session IDs.