## Allow the sample to connect
For security, new Sendbird applications turn off logging in without an access token by default. This sample logs in with only a user ID, so turn it on only in a **test application**.

In the [Sendbird Dashboard](https://dashboard.sendbird.com), select your application, go to **Settings > Application > Security**, and set **Access token permission** to **Read & Write**. Then select **Save**.

Or use the [Sendbird CLI](https://tools.docs.sendbird.com/readme/quickstart) 0.7.0 or later, which requires Node.js 22.23.4+ (22.x) or 24.22.1+ (24.x). In `sendbird setup`, select your **test application** and save it as the default, because the next command changes that application.

```bash
npm install -g @sendbird/cli@latest
sendbird setup
sendbird app auth-policy set --guest-user-policy 0 --yes
```

To turn it off again, run the last command with `--guest-user-policy 2`.

A user who has been issued a token always needs it, so log in with a user ID that has none.

> **Warning**: With this setting, anyone who has your application ID can log in as any user who has no token. Don't use it in production. Select **Deny login**, and authenticate users with a token.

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
