# Google Maps API Key Setup

This project uses the Google Maps SDK for Android, which requires a Google Maps API key to display the map correctly.

The API key is not included in the repository for security reasons. Each developer needs to create their own key and add it locally.

---

## 1. Create a Google Cloud project

1. Go to Google Cloud Console --> https://console.cloud.google.com/
2. Create a new project, or use an existing one 
3. Make sure billing is enabled for the project --> https://console.cloud.google.com/billing
4. Enable **Maps SDK for Android** for the project --> https://console.cloud.google.com/marketplace

You can enable it by going to the Google Cloud Marketplace or API Library and searching for **Maps SDK for Android**.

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
```

4. Add your SHA-1 certificate fingerprint
5. Under **API restrictions**, restict the key to "Maps SDK for Android"
6. Save the changes 

---

## 4. Get your SHA-1 fingersprint
You can get your debug SHA-1 fingerprint by running:

```text
./gradlew signingReport
```
Look for the debug variant and copy the value next to SHA1

Example: 
```bash
Variant: debug
SHA1: 12:34:56:AB:CD.....
```
Use this SHA-1 value when adding the Android app restriction in Google Cloud Console

---

5. Add the API key locally
In the root of the project, open or create the file:
```text
local.properties
```
Add the following line:
```text
MAPS_API_KEY=your_google_maps_api_key_here
```
Replace ''your_google_maps_api_key_here'' with your real API key.

**Do not commmit this file to GitHub**
