# Mobile App Development Theory — Assignment No 1

**Name:** m umair saqib\
**Reg No:** 242201045\
**Class:** bscs 5\
**Section:** A

---

## Question No 1: Android Application Release and Publishing Process

### 1. Android Application Versioning (`versionCode` and `versionName`)

Versioning is a critical component of Android application lifecycle management. It enables both the Android operating system and the Google Play Store to distinguish between different releases of an app, enforce upgrade paths, and communicate release updates to end-users.

#### 1.1 `versionCode` vs. `versionName`

* **`versionCode` (Integer):**
  * An internal positive integer value used by the Android system and app stores to determine whether one version of an application is more recent than another.
  * It is **not** displayed to users.
  * Higher integers represent newer releases (e.g., `1`, `2`, `3`, ..., `102`).
* **`versionName` (String):**
  * A user-facing string value representing the release version (commonly following Semantic Versioning: `MAJOR.MINOR.PATCH`, such as `"1.0.0"`, `"1.2.4"`, or `"2.0-beta"`).
  * It is displayed on the Google Play Store listing and in the device's App Info settings.
  * The Android system does not rely on this string for update logic.

#### 1.2 Why Versioning is Essential for App Updates

1. **Upgrade Verification:** The Android OS compares the `versionCode` of an incoming package against the currently installed package to prevent accidental downgrades.
2. **Store Distribution:** Google Play uses `versionCode` to serve the correct update to users and manage staged rollouts across testing tracks (Internal, Closed, Open, and Production).
3. **Crash & Analytics Tracking:** Tools like Firebase Crashlytics map crashes and performance metrics to specific `versionCode` and `versionName` pairs, making debugging manageable.

#### 1.3 Issues if `versionCode` is Not Incremented

* **Google Play Upload Rejection:** Google Play Console strictly rejects any uploaded APK or AAB that shares a `versionCode` with a previously uploaded artifact, returning an error such as: *"Version code X has already been used. Try another version code."*
* **Installation Failure on Devices:** Users attempting to update the app via sideloading or store updates will encounter update failures or `INSTALL_FAILED_VERSION_DOWNGRADE` errors.
* **Ambiguous Release Tracking:** Multiple builds would appear identical to the system, causing severe confusion during QA testing and production rollbacks.

#### 1.4 Where These Values are Defined and Modified in Android Studio

In modern Android Studio projects using Gradle Kotlin DSL, these values are defined inside the module-level **`app/build.gradle.kts`** (or `app/build.gradle` for Groovy) file within the `defaultConfig` block:

```kotlin
android {
    defaultConfig {
        applicationId = "com.umair.helloworldrelease"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0.0"
    }
}
```

Alternatively, developers can modify them through the graphical interface in Android Studio by navigating to: **File $\rightarrow$ Project Structure $\rightarrow$ Modules $\rightarrow$ `app` $\rightarrow$ Default Config Tab**.

---

### 2. Application Signing, Keystore Security, and Build Formats

#### 2.1 Concept and Importance of Application Signing

Every Android application must be digitally signed with a certificate before it can be installed on a device or uploaded to the Google Play Store.

* **Authenticity & Integrity:** Signing proves that the application comes from the legitimate developer and ensures that the APK/AAB has not been tampered with or injected with malware after compilation.
* **Update Continuity:** Android verifies that an update is signed with the exact same cryptographic key as the currently installed version before allowing the update to proceed.

#### 2.2 Role of the Keystore (`.jks`) File

A **Java KeyStore (`.jks` or `.keystore`)** is a secure binary repository that holds cryptographic private keys and public key certificates.

* It contains one or more **key aliases**, each protected by its own password in addition to the overall keystore password.
* **Google Play App Signing:** When using Google Play App Signing (mandatory for new apps), your local `.jks` file serves as the **Upload Key**. You sign your AAB with it before uploading, and Google verifies your identity before re-signing the final APKs delivered to users with the securely stored App Signing Key.

#### 2.3 Difference Between APK and AAB Formats

| Feature | APK (Android Package Kit) | AAB (Android App Bundle) |
| :--- | :--- | :--- |
| **Purpose** | Directly installable package on Android devices. | Publishing format uploaded to Google Play Store. |
| **Download Size** | Larger (contains resources for all screen densities, languages, and CPU architectures). | Smaller (Google Play generates optimized split APKs specific to each user's device). |
| **Play Store Status** | Deprecated for new app submissions (still used for testing/sideloading). | **Mandatory** for all new apps published on Google Play. |
| **Dynamic Delivery** | Does not support dynamic feature modules natively. | Supports Play Feature Delivery (on-demand modules). |

#### 2.4 Step-by-Step: Generating a Signed Release Build (AAB) in Android Studio

1. Open the project in **Android Studio**.
2. From the top menu, select **Build $\rightarrow$ Generate Signed Bundle / APK...**.
3. Choose **Android App Bundle** and click **Next**.
4. In the Key Store path section:
   * Click **Create new...** if you do not have a keystore.
   * Choose a secure destination path (outside the public source code folder) and name it (e.g., `upload-keystore.jks`).
   * Set a strong **Keystore password**, **Key alias** (e.g., `upload_key`), **Key password**, validity period (minimum 25 years recommended), and certificate details (Name, Organization, Country).
   * Click **OK**.
5. Click **Next**, select the **release** build variant, and click **Create**.
6. Android Studio compiles, optimizes (with R8/ProGuard if enabled), signs, and outputs the final bundle at: `app/release/app-release.aab`.

#### 2.5 Security Precautions for Keystore Files and Credentials

* **Never Commit to Version Control:** Add `*.jks`, `*.keystore`, and `keystore.properties` to `.gitignore` so credentials are never pushed to GitHub or GitLab.
* **Use Environment Variables or Properties Files:** Store passwords externally in a local `keystore.properties` file or CI/CD encrypted secrets rather than hardcoding them in `build.gradle.kts`.
* **Encrypted Backups:** Store encrypted copies of the `.jks` file and passwords in a secure password manager (e.g., Bitwarden, 1Password) or offline encrypted vault.
* **Least Privilege Access:** Restrict access to the keystore to authorized release engineers only.

---

### 3. Google Play Console Publishing Workflow

#### 3.1 Requirements for Creating a Developer Account

* A verified **Google Account**.
* A one-time **registration fee of \$25 USD** paid via an accepted credit/debit card.
* **Identity Verification:** Valid government-issued photo ID and proof of residential address (or D-U-N-S number and business registration documents for Organization accounts).
* Acceptance of the **Google Play Developer Distribution Agreement**.
* **Testing Requirement (Personal Accounts):** New personal developer accounts must run a closed test with at least **12 opted-in testers for 14 continuous days** before applying for Production access.

#### 3.2 Major Steps in Submitting an App for Release

1. **Create App:** In Play Console, select *All apps $\rightarrow$ Create app*, enter the App Name, default language, type (App/Game), and pricing (Free/Paid).
2. **Complete Store Listing:** Provide short description (80 chars), full description (4,000 chars), app icon ($512 \times 512$ px), feature graphic ($1024 \times 500$ px), and high-resolution phone/tablet screenshots.
3. **Complete App Content Declarations:**
   * **Privacy Policy URL**
   * **App Access** (provide test credentials if the app requires login)
   * **Ads declaration**, **Content Rating** (IARC questionnaire), **Target Audience**, and **Data Safety** form.
4. **Configure Release Track:** Choose a track (*Internal testing*, *Closed testing*, *Open testing*, or *Production*).
5. **Upload Signed AAB:** Upload `app-release.aab`, enter Release Name and Release Notes.
6. **Review & Rollout:** Resolve any warnings/errors, click **Next**, and select **Start rollout**. Google then reviews the app before it goes live.

#### 3.3 Common Errors & Rejection Reasons and Prevention Strategies

| Common Error / Rejection Reason | Cause | Prevention Strategy |
| :--- | :--- | :--- |
| **Duplicate `versionCode`** | Uploading an AAB with a version code already used in Play Console. | Always increment `versionCode` by at least $+1$ before each release build. |
| **Target API Level Violation** | App targets an outdated Android SDK below Google Play's annual minimum requirement. | Regularly update `targetSdk` and `compileSdk` in `build.gradle.kts` to the latest required API level. |
| **Privacy Policy / Data Safety Mismatch** | Missing privacy policy URL or failing to disclose third-party SDK data collection. | Accurately audit all SDKs and declare every collected data type in the Data Safety section. |
| **Signing Key Mismatch** | Uploading a bundle signed with a different key than the registered Upload Key. | Back up your `.jks` file securely; if lost, submit an Upload Key Reset request via Play Console. |
| **Broken Functionality / Crashes** | App crashes on launch or displays broken UI on reviewer test devices. | Perform thorough testing on physical devices and review the **Pre-launch Report** in Play Console. |

---

### 4. Practical Component: "Hello World" Android App Release Preparation

Below is the complete project structure and source code for the simple **Hello World** Android application prepared for release with `versionCode = 1` and `versionName = "1.0.0"`.

#### 4.1 Project Directory Structure

To package this as a `.zip` file for submission, create the following folder hierarchy:

```text
HelloWorldRelease/
├── build.gradle.kts
├── settings.gradle.kts
└── app/
    ├── build.gradle.kts
    └── src/
        └── main/
            ├── AndroidManifest.xml
            ├── java/com/umair/helloworldrelease/
            │   └── MainActivity.kt
            └── res/layout/
                └── activity_main.xml
```

#### 4.2 Root `settings.gradle.kts`

```kotlin
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "HelloWorldRelease"
include(":app")
```

#### 4.3 Module `app/build.gradle.kts` (Release & Versioning Configuration)

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.umair.helloworldrelease"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.umair.helloworldrelease"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0.0"
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_1_8
        targetCompatibility = JavaVersion.VERSION_1_8
    }
    kotlinOptions {
        jvmTarget = "1.8"
    }
}

dependencies {
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.11.0")
}
```

#### 4.4 `app/src/main/AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:allowBackup="true"
        android:label="Hello World Release"
        android:supportsRtl="true"
        android:theme="@style/Theme.Material3.DayNight.NoActionBar">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

#### 4.5 `app/src/main/java/com/umair/helloworldrelease/MainActivity.kt`

```kotlin
package com.umair.helloworldrelease

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
    }
}
```

#### 4.6 `app/src/main/res/layout/activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical"
    android:padding="24dp">

    <TextView
        android:id="@+id/tvHelloWorld"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World!"
        android:textSize="28sp"
        android:textStyle="bold" />

    <TextView
        android:id="@+id/tvVersionInfo"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="12dp"
        android:text="Version 1.0.0 (Build 1)"
        android:textSize="16sp" />

</LinearLayout>
```

#### 4.7 Verification & Release Build Output Simulation

After configuring the above files and executing **Build $\rightarrow$ Generate Signed Bundle / APK $\rightarrow$ Android App Bundle** in Android Studio:

1. **Keystore Configuration:**
   * Keystore Path: `.../keystores/umair-upload-key.jks`
   * Key Alias: `upload_key`
2. **Build Variant Selected:** `release`
3. **Final Output Artifact:**
   * Location: `HelloWorldRelease/app/release/app-release.aab`
   * Package Name: `com.umair.helloworldrelease`
   * `versionCode`: `1`
   * `versionName`: `"1.0.0"`
4. **Checklist Before Upload:**
   * Insert your own Android Studio screenshots here showing:
     * `[Insert Screenshot 1: app/build.gradle.kts versionCode and versionName]`
     * `[Insert Screenshot 2: Generate Signed Bundle dialog with Keystore configuration]`
     * `[Insert Screenshot 3: File Explorer showing generated app-release.aab]`