# Google Maps API Key Setup

This project uses the Google Maps SDK for Android, which requires a Google Maps API key to display the map correctly.

The API key is not included in the repository for security reasons. Each developer needs to create their own key and add it locally.

---

## 1. Create a Google Cloud project

1. Go to Google Cloud Console --> https://console.cloud.google.com/
2. Create a new project, or use an existing one 
3. Make sure billing is enabled for the project --> https://console.cloud.google.com/billing
4. Go to marketplace and enable **Google maps SDK** for the new project --> https://console.cloud.google.com/marketplace
5. Enable google maps in cloud console
   - Specify "Android apps" and generate a SHA1

---

## 2. Create an API key

1. Go to **Google Maps Platform → Credentials**.
2. Click **Create credentials**.
3. Select **API key**.
4. Copy the generated key.

Google recommends restricting the key before using it in production.

---

## 3. Restrict the API key

For better security, restrict the key so it only works with this Android app.

In Google Cloud Console:

1. Open the API key.
2. Under **Application restrictions**, select **Android apps**.
3. Add the app package name:

```text
com.matildaerenius.bookmap