## Create test users and access tokens
The sample logs in with a user ID and an access token. Use the [Sendbird CLI](https://tools.docs.sendbird.com/readme/quickstart) 0.7.0 or later, which requires Node.js 22.23.4+ (22.x) or 24.22.1+ (24.x), to create a test user with an access token. In `sendbird setup`, select the application you use for this sample and save it as the default.

```bash
npm install -g @sendbird/cli@latest
sendbird setup
sendbird chat user create --user-id sample-user-1 --nickname "Sample User 1" --profile-url "" --issue-access-token true --secret-output ~/sample-user-1.json --yes
```

The command saves the user to a new file in your home directory. Open the file, and use the `access_token` value to log in.

To get a token for an existing user, run the following command. It replaces the user's current token. The output file must not exist yet, so use a new file name each time.

```bash
sendbird chat user token issue --id USER_ID --secret-output ~/USER_ID-token.json --yes
```

The sample keeps the access token only in memory, so enter it again each time you reload the page. Don't put an access token in source code, `tokens.js`, or URLs.

## How to run

1. Open `tokens.js`, fill the `BANUBA_CLIENT_TOKEN` and `SENDBIRD_APP_ID`.

```
window.BANUBA_CLIENT_TOKEN = "xxxxxxxx";
window.SENDBIRD_APP_ID = "xxxxxxx";
```

2. Run the sample using `npx live-server`.

```
npx live-server
```

3. Open [localhost:8080](localhost:8080).
