## Allow the sample to connect
New Sendbird applications block login without an access token by default. This sample logs in with only a user ID, so allow it in a **test application**.

In the [Sendbird Dashboard](https://dashboard.sendbird.com), select your application, go to **Settings > Application > Security**, and set **Access token permission** to **Read & Write**. Then select **Save**.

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
