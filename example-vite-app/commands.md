# NPM Configs for Private repo

## NPM

Create `.env` file or set environment variables as below:

```bash
NEXUSCLOUD_URL=repo.nexuscloud.aws.rabo.cloud
NEXUSCLOUD_USERNAME=<Your token Username from Nexus>
NEXUSCLOUD_PASSWORD=<Your token Password from Nexus>
```

Then load the env file:

```bash
# Excludes lines starting with # and empty/whitespace-only lines
export $(grep -Ev '^\s*#|^\s*$' .env | xargs)
```

Then run the following commands to setup npm to use the nexus registry:

```bash
# Base64 of "username:password" with no trailing newline
export NPM_AUTH="$(printf '%s:%s' "$NEXUSCLOUD_USERNAME" "$NEXUSCLOUD_PASSWORD" | base64)"

npm config set registry="https://$NEXUSCLOUD_URL/repository/gr-npm-15/" --location=project --loglevel verbose

npm config set //$NEXUSCLOUD_URL/repository/gr-npm-15/:_auth=$NPM_AUTH --location=project --loglevel verbose
```

You can verify the config by running:

```bash
# See effective project config
npm config list --location=project

# Check auth (optional)
npm whoami --registry=https://$NEXUSCLOUD_URL/repository/gr-npm-15/
```

Test

```bash
npm install @microsoft/tsdoc

npm uninstall @microsoft/tsdoc
```

## To be sorted

To make sure you're using Nexus firewall, run the following command: `npm config list`. In the output, you should see this line:

`registry = "https://nexus3.rabobank.nl/repository/npmjs/"`

If you do NOT see this line, run the following command.

```bash
npm config set registry="https://nexus3.rabobank.nl/repository/npmjs/" --location=project --loglevel verbose

# npm config set //https://nexus3.rabobank.nl/repository/npmjs/:_auth=$base64 --location=project --loglevel verbose
```
