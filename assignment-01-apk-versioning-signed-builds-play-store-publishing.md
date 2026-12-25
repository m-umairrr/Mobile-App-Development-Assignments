# Assignment 01: Android App Versioning, Signed Builds, and Google Play Publishing

**Name:** m umair saqib\
**Reg No:** 242201045\
**Class:** bscs 5\
**Section:** A

---

## Understanding Questions

### Part 1: APK Versioning

#### 1. What are `versionCode` and `versionName`, and why are they important?

* **`versionCode`** is an internal positive integer used by the Android operating system and the Google Play Store to identify the release sequence of an application. Users never see this number; the system only checks whether a new release has a higher integer than the currently installed one.
* **`versionName`** is a human-readable string (commonly formatted as `MAJOR.MINOR.PATCH`, such as `"1.0.0"` or `"2.1.3"`) shown to users on the Google Play Store listing and in the device's App Info screen.
* **Why they are important:** Together, they allow Android to safely manage app updates, prevent accidental downgrades, communicate release milestones to users, and help developers track crashes and feedback against specific builds.

#### 2. What happens if you don't increase the `versionCode` when updating your app?

* **Google Play Console Rejection:** The Play Store will reject the upload with an error stating that the version code has already been used.
* **Failed Device Updates:** Devices will refuse to treat the new package as an update (resulting in errors such as `INSTALL_FAILED_VERSION_DOWNGRADE` when sideloading or updating).
* **Release Confusion:** QA teams, analytics tools, and crash reporters will not be able to distinguish between the old and new builds.

#### 3. Where can you find and edit these values in Android Studio?

* **In code:** Inside the module-level Gradle file **`app/build.gradle.kts`** (or `app/build.gradle`) under the `android { defaultConfig { ... } }` block:

  ```kotlin
  defaultConfig {
      applicationId = "com.umair.helloworldrelease"
      minSdk = 24
      targetSdk = 34
      versionCode = 1
      versionName = "1.0.0"
  }
  ```
* **Via GUI:** Navigate to **File $\rightarrow$ Project Structure $\rightarrow$ Modules $\rightarrow$ `app` $\rightarrow$ Default Config** tab.

---

### Part 2: Generating a Signed Build

#### 4. What is a `.jks` (keystore) file, and why is it critical?

A **`.jks` (Java KeyStore)** file is a secure, password-protected binary container that stores the cryptographic private keys and public certificates used to digitally sign an Android application. It is critical because:

* It **proves developer identity and authenticity** so the Android system knows the app genuinely came from you and has not been tampered with.
* It **enables future updates**—Android will only allow an app update if it is signed with the exact same key as the original installation (or verified via your registered Upload Key in Google Play App Signing).

#### 5. What's the difference between `.apk` and `.aab` files?

| Feature | `.apk` (Android Package Kit) | `.aab` (Android App Bundle) |
| :--- | :--- | :--- |
| **Role** | Directly installable package on Android devices. | Publishing format uploaded to Google Play Store. |
| **App Size** | Larger (bundles resources for all screen densities, languages, and CPU ABIs). | Smaller (Google Play generates optimized split APKs tailored to each device). |
| **Play Store Status** | Mainly used for local testing and sideloading. | **Mandatory** for new apps submitted to Google Play. |
| **Dynamic Delivery** | Not natively supported. | Supports on-demand Play Feature Delivery modules. |

#### 6. Explain step-by-step how to generate a signed release file in Android Studio.

1. Open the project in **Android Studio**.
2. Click **Build $\rightarrow$ Generate Signed Bundle / APK...** from the top menu.
3. Select **Android App Bundle** and click **Next**.
4. Under **Key store path**, click **Create new...** (or **Choose existing...** if you already have a `.jks` file).
5. Fill in the keystore path, keystore password, key alias, key password, validity (25+ years recommended), and certificate identity details, then click **OK**.
6. Click **Next**, select the **release** build variant, and click **Create**.
7. Android Studio compiles, signs, and outputs the final bundle at `app/release/app-release.aab`.

#### 7. What precautions should you take with your keystore file and passwords?

* **Exclude from Git / Version Control:** Add `*.jks`, `*.keystore`, and `keystore.properties` to `.gitignore` so secrets are never pushed publicly.
* **Keep Encrypted Backups:** Store encrypted copies of both the `.jks` file and its passwords in a secure password manager or offline encrypted drive.
* **Avoid Hardcoding Passwords:** Reference passwords via environment variables or a local `keystore.properties` file rather than writing them directly into `build.gradle.kts`.
* **Restrict Access:** Only share release signing credentials with authorized team members.

---

### Part 3: Publishing to Google Play

#### 8. What is required to open a Google Play Developer account?

* A Google account.
* A one-time **\$25 USD registration fee** paid via credit or debit card.
* **Identity verification** (valid government-issued photo ID and address details; organizations additionally need a D-U-N-S number and business documentation).
* Agreement to the **Google Play Developer Distribution Agreement**.
* For new personal accounts: completing a **closed test with at least 12 opted-in testers for 14 continuous days** before applying for Production access.

#### 9. List the major steps involved in publishing an app on the Google Play Console.

1. **Create the App:** Click *Create app* and set the app name, default language, category (App/Game), and pricing (Free/Paid).
2. **Set Up the Store Listing:** Add short and full descriptions, app icon ($512 \times 512$ px), feature graphic ($1024 \times 500$ px), and screenshots.
3. **Complete App Content Declarations:** Provide a Privacy Policy URL, App Access credentials (if login is required), Ads declaration, Content Rating (IARC), Target Audience, and Data Safety form.
4. **Select a Release Track:** Choose Internal Testing, Closed Testing, Open Testing, or Production.
5. **Upload the Signed AAB:** Upload `app-release.aab`, enter a release name, and add release notes.
6. **Review and Roll Out:** Fix any errors or warnings, review the release summary, and click **Start rollout** to submit for Google's review.

#### 10. What common errors or rejections might occur during app submission, and how can they be avoided?

| Common Error / Rejection | Cause | How to Avoid |
| :--- | :--- | :--- |
| **Duplicate `versionCode`** | Reusing a version code already uploaded to Play Console. | Always increment `versionCode` by $+1$ before generating a new release build. |
| **Outdated `targetSdk`** | Targeting an Android API level below Google Play's minimum requirement. | Update `targetSdk` and `compileSdk` regularly to the latest required API level. |
| **Privacy / Data Safety Issues** | Missing privacy policy or inaccurate data collection disclosures. | Audit all third-party SDKs and accurately complete the Data Safety form and privacy policy. |
| **Signing Key Mismatch** | Signing the AAB with a different key than the registered Upload Key. | Back up your `.jks` file carefully; request an Upload Key reset only if lost. |
| **App Crashes / Broken UI** | Unhandled crashes or layout bugs on reviewer devices. | Test thoroughly on multiple devices/emulators and inspect the **Pre-launch Report**. |

---

## Practical Task Summary

A basic **"Hello World"** Android application (`HelloWorldRelease`) is prepared to simulate the release workflow:

1. **Versioning Configured (`app/build.gradle.kts`):**
   * `applicationId = "com.umair.helloworldrelease"`
   * `versionCode = 1`
   * `versionName = "1.0.0"`
2. **Signed Release Bundle Generated:**
   * Build option: **Build $\rightarrow$ Generate Signed Bundle / APK $\rightarrow$ Android App Bundle**
   * Build variant: `release`
   * Output artifact: `app/release/app-release.aab`
3. **Simulation Evidence Placeholders:**
   * `[Insert Screenshot 1: app/build.gradle.kts showing versionCode and versionName]`
   * `[Insert Screenshot 2: Generate Signed Bundle window]`
   * `[Insert Screenshot 3: Output folder showing app-release.aab]`