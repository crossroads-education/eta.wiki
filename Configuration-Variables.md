## Auth
- `auth.provider: string` Passport name for the authentication strategy you want Eta to use. Per-host.

## AWS
AWS variables are not used by default - they're provided to give modules a global context for AWS access. All per-host.
- `aws.accessKeyId: string` AWS access key ID
- `aws.secretAccessKey: string` AWS secret access key
- `aws.region: string` AWS region (_us-east-1_, etc)
- `aws.bucketName: string` Default S3 bucket name

## DB
The database configuration is passed directly to TypeORM, and is different depending on your database driver. Please see http://typeorm.io/#/connection-options for driver options.

## Dev
- Dev mode enables several features, such as:
  - Live template (Pug) reloading (`express.disable("view cache")`)
  - Pretty output for rendered Pug (`express.locals.pretty = true`)
  - Live controller reloading (normally, controller changes require a server restart)
  - No caching for static files (normally, cache headers are sent with static files)
  - No caching for static file locations (normally, adding or removing static files requires a server restart)
- `dev.enable: boolean` Whether or not to enable development mode. Server-wide.

## HTTP
- `http.host: string` Automatically set. Per-host.
- `http.port: number` Port to listen on for HTTP connections. Server-wide.

## HTTPS
All server-wide.
- `https.enable: boolean` Whether or not to start an HTTPS server alongside the HTTP server. If true, the `publicKey`, `privateKey`, and `port` variables should also be set.
- `https.chainKey: string` The path of the SSL certificate authority (chain) file.
- `https.publicKey: string` The path of the SSL public certificate file
- `https.privateKey: string` The path of the SSL private key file
- `https.port: number` Port to listen on for HTTPS connections.
- `https.realPort: number` The port that the HTTPS server is publicly available at. This is the port that the HTTP server redirects to.

## Logger
All server-wide.
- `logger.logDatabaseQueries: boolean` If true, all database queries are logged to console and file. Default false.
- `logger.outputToConsole: boolean` If true, all logging calls will also output to console. Default true.

## Server
- `server.timezone: string` The timezone that should be used by Eta. Server-wide.

## Session
All server-wide.
- `session.host: string` Hostname for the Redis server.
- `session.port: number` Port for the Redis server.
- `session.secret: string` Unique string (usually random) to help encode session IDs.