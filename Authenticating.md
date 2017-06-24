## Prerequisites

1. Install the [Bluemix Command Line Client](https://console.bluemix.net/docs/cli/reference/bluemix_cli/index.html#getting-started).
2. Login to your org and space using the CLI.
  ```
  bx target https://api.ng.bluemix.net
  bx login --sso
  ```

## Find Your Space ID

```
bx space SPACE --guid

c89c898-8bf9f-8cf3-83919fsc #This is your spaceId
```

## Find your Org ID

```
bx org ORG --guid

d7d7802-8bf9f-8cf3-83919fsc #This is your orgId
```

## Find your token

```
bx iam oauth-tokens

IAM token: Bearer XXXXXXXXXXXX
UAA token: Bearer TOKEN #copy TOKEN
```
