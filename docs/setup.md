## Setup: push credentials

The apps receive push messages through Google's push service, so running the
study requires your own credentials. Setting them up takes about 15 minutes and is free.

| Used by                      | What you need                                              |
| ---------------------------- | ---------------------------------------------------------- |
| Native app, React Native app | A Firebase project with Cloud Messaging                    |
| Backend                      | A Firebase service account key and a VAPID key pair        |
| PWA                          | Nothing of its own; it uses the backend's VAPID public key |

The test device must have Google Play services, so rooted devices may not work correctly. The apps do not need to be
published on Google Play.

### 1. Create a Firebase project

1. Open the Firebase console and sign in with a Google account.
2. Create a new project.
3. Leave Google Analytics disabled. Only Cloud Messaging is used.

### 2. Register the two Android apps

Register each app separately in the project, using the application IDs from
this repository:

| App          | Application ID                  | Config file goes to                                  |
| ------------ | ------------------------------- | ---------------------------------------------------- |
| Native       | `[native application id]`       | `apps/native/app/google-services.json`               |
| React Native | `[react native application id]` | `apps/react-native/android/app/google-services.json` |

For each app:

1. On the project overview page, add an Android app.
2. Enter the application ID exactly as above. It cannot be changed later.
3. Skip the SHA-1 field. Cloud Messaging does not need it.
4. Download `google-services.json` and place it at the path in the table.

### 3. Create a service account key for the backend

1. In the Firebase console, open Project settings, then Service accounts.
2. Generate a new private key and download the JSON file.
3. Store the file outside the repository.

This file is a secret. If it is ever committed, revoke the key in the console
and generate a new one!

### 4. Generate VAPID keys for Web Push

Run once:

```
pnpm dlx web-push generate-vapid-keys
```

Keep the same key pair for the whole study. Generating new keys invalidates
existing push subscriptions.

### 5. Configure the backend

Copy `backend/.env.example` to `backend/.env` and fill in the values:

```
GOOGLE_APPLICATION_CREDENTIALS=/absolute/path/to/service-account.json
VAPID_PUBLIC_KEY=
VAPID_PRIVATE_KEY=
VAPID_SUBJECT=mailto:you@example.org
```

`VAPID_SUBJECT` is a contact address in `mailto:` or `https:` form.
