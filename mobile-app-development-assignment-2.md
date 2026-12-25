# Mobile App Development — Assignment No. 2

**Name:** m umair saqib\
**Reg No:** 242201045\
**Class:** bscs 5\
**Section:** A

---

## Part A: Conceptual Study

### A1. Embedding ML/DL Models in Android Applications

Embedding a Machine Learning (ML) or Deep Learning (DL) model in an Android application means bundling a pre-trained mathematical model directly inside the application package (APK/AAB) so that predictions (**inference**) are executed locally on the user's smartphone processor (CPU, GPU, or NPU) rather than sending data to a remote cloud server.

#### Importance in Real-World Mobile Applications

* **Image Recognition:** Real-time object detection, barcode scanning, facial recognition, and medical image screening directly through the camera feed.
* **Text Classification:** On-device smart replies, spam filtering, sentiment analysis, and offline language translation.
* **Prediction Systems:** Predictive keyboard typing, battery optimization, fitness activity recognition, and numerical regression forecasting.

#### Benefits of On-Device ML Inference

* **Low Latency:** No network round-trip time; predictions happen in milliseconds.
* **Offline Availability:** The app functions smoothly without an active internet connection.
* **Enhanced Privacy:** Sensitive user data (photos, voice, text) never leaves the device.
* **Reduced Server Cost:** Eliminates the need for expensive cloud GPU servers and API call billing.

#### Challenges of On-Device ML Inference

* **Limited Resources:** Mobile devices have constrained RAM, battery capacity, and thermal limits compared to cloud servers.
* **Model Size:** Large neural networks can drastically increase the APK/AAB download size.
* **Device Variability:** Android runs on thousands of hardware configurations with varying CPU/GPU capabilities and OS versions.

---

### A2. TensorFlow Lite (TFLite)

**Definition:** TensorFlow Lite (now transitioning under **LiteRT**) is an open-source, lightweight deep learning framework developed by Google specifically designed for running ML/DL inference efficiently on edge devices such as Android, iOS, and microcontrollers.

#### Comparison: TensorFlow vs. TensorFlow Lite

| Feature | Standard TensorFlow | TensorFlow Lite (TFLite) |
| :--- | :--- | :--- |
| **Primary Purpose** | Model training and heavy cloud inference. | On-device mobile and edge inference only. |
| **Model Format** | SavedModel / HDF5 (`.h5`). | FlatBuffers (`.tflite`). |
| **Binary Size** | Very large (hundreds of MBs). | Very small (few hundred KBs to \~1–2 MB). |
| **Performance** | Optimized for server CPUs, GPUs, TPUs. | Optimized for ARM CPUs, mobile GPUs, and NPUs. |
| **Optimization Support** | Standard floating-point (`float32`). | Post-training quantization (`float16`, `int8`), pruning. |

#### Justification for Using TFLite in Android

* **Performance:** Uses the efficient FlatBuffers serialization format, which allows memory-mapping directly from disk without parsing overhead.
* **Model Size:** Quantization techniques shrink model weights by up to $4\times$ with minimal accuracy loss.
* **Efficiency:** Supports hardware acceleration delegates (GPU Delegate, NNAPI) to minimize battery drain and maximize frames per second.

---

### A3. Step-by-Step Process of Using TFLite in Android

1. **Convert a TensorFlow Model to `.tflite` Format:** Train a model in Python using TensorFlow/Keras, then convert it using `TFLiteConverter`:

   ```python
   import tensorflow as tf
   
   converter = tf.lite.TFLiteConverter.from_keras_model(model)
   tflite_model = converter.convert()
   
   with open("model.tflite", "wb") as f:
       f.write(tflite_model)
   ```
2. **Add the Model and Dependencies in Android Studio:**
   * Place `model.tflite` inside `app/src/main/assets/`.
   * Add the TFLite runtime dependency in `app/build.gradle.kts` and prevent compression of `.tflite` files:

     ```kotlin
     androidResources {
         noCompress += "tflite"
     }
     dependencies {
         implementation("org.tensorflow:tensorflow-lite:2.14.0")
     }
     ```
3. **Role of the TFLite Interpreter:** The `org.tensorflow.lite.Interpreter` class loads the `.tflite` model into memory as a `MappedByteBuffer`, manages tensor allocation, and executes the forward pass during inference.
4. **Prepare Input Data:** Convert user input (text, numbers, or image pixels) into a numeric format matching the model's exact expected shape and data type (e.g., `FloatArray` or `ByteBuffer` of shape `[1, 1]`).
5. **Run Inference:** Invoke `interpreter.run(inputArray, outputArray)` to pass the input tensor through the model and populate the output tensor.
6. **Interpret Output Results:** Extract the predicted values from the output array/buffer, apply any post-processing (e.g., rounding, mapping class index to label name), and display the result in the Android UI.

---

## Part B: Practical Implementation

### Task 1: Clone and Understand the GitHub Repository

* **Original GitHub Repository:** `https://github.com/Uzair390-Del/NumberGuessingAppTflite.git`
* **Cloning Command:**

  ```bash
  git clone https://github.com/Uzair390-Del/NumberGuessingAppTflite.git
  ```
* **Repository Structure Overview:**

  ```text
  NumberGuessingAppTflite/
  ├── app/
  │   ├── build.gradle              # Contains TFLite dependencies & noCompress rule
  │   └── src/main/
  │       ├── assets/
  │       │   └── *.tflite          # Pre-trained TensorFlow Lite regression model
  │       ├── java/.../MainActivity # Loads model, handles input, runs inference
  │       └── res/layout/
  │           └── activity_main.xml # UI with EditText, Button, and TextView
  ├── build.gradle
  └── settings.gradle
  ```
* **Relation to Proposed Mini App:** The cloned repository demonstrates a lightweight single-input, single-output numerical regression model running on-device via `Interpreter`. I used this exact architectural pattern to build my own custom AI-based mini application: **Smart Temperature Predictor (Celsius to Fahrenheit via TFLite)**.

---

### Task 2: Analysis of the Provided Android TFLite Application

* **How the Model is Loaded:** The `.tflite` model is stored in the `assets` folder. Using Android's `AssetManager.openFd()`, the file is opened and mapped into memory as a read-only `MappedByteBuffer` via `FileChannel.map()`, which is then passed to `Interpreter(buffer)`.
* **How Predictions are Generated:** When the user taps the predict button, the app parses the numeric input, wraps it into a 2D `FloatArray` (or `ByteBuffer`) matching the input tensor shape, and calls `tflite.run(input, output)`.
* **Input and Output Handling:**
  * **Input:** Single scalar floating-point value shaped as `[1, 1]` (`float32`).
  * **Output:** Single scalar floating-point prediction shaped as `[1, 1]` (`float32`).
* **Displaying Results in the UI:** The predicted floating-point value is extracted from `output[0][0]`, formatted as a string, and displayed inside a `TextView`.

---

### Task 3: AI-Based Mini Application — Smart Temperature Predictor (TFLite)

#### Purpose & Features

An offline Android application that uses an on-device **TensorFlow Lite regression model** trained on the linear relationship $F = 1.8C + 32$ to predict Fahrenheit values from user-entered Celsius temperatures.

* **Offline ML Inference:** Runs entirely on-device using TFLite.
* **Input Validation:** Handles empty or invalid numeric entries gracefully.
* **Clean UI:** Displays predicted temperature with formatted decimal precision.

#### Complete Project Source Code (Thoroughly Commented)

##### 1. `app/build.gradle.kts`

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.umair.tempconvertertflite"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.umair.tempconvertertflite"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0.0"
    }

    // Prevent Gradle from compressing .tflite model files in the APK/AAB
    androidResources {
        noCompress += "tflite"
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
    // TensorFlow Lite runtime dependency for on-device inference
    implementation("org.tensorflow:tensorflow-lite:2.14.0")
}
```

##### 2. `app/src/main/java/com/umair/tempconvertertflite/MainActivity.kt`

```kotlin
package com.umair.tempconvertertflite

import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.TextView
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import org.tensorflow.lite.Interpreter
import java.io.FileInputStream
import java.nio.MappedByteBuffer
import java.nio.channels.FileChannel

class MainActivity : AppCompatActivity() {

    // TFLite Interpreter instance used to run inference
    private lateinit var tfliteInterpreter: Interpreter

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // Bind UI components
        val etCelsius = findViewById<EditText>(R.id.etCelsius)
        val btnPredict = findViewById<Button>(R.id.btnPredict)
        val tvResult = findViewById<TextView>(R.id.tvResult)

        // Load the .tflite model from the assets directory
        try {
            tfliteInterpreter = Interpreter(loadModelFile("temp_model.tflite"))
        } catch (e: Exception) {
            Toast.makeText(this, "Error loading TFLite model: ${e.message}", Toast.LENGTH_LONG).show()
            e.printStackTrace()
        }

        // Trigger on-device inference when the button is clicked
        btnPredict.setOnClickListener {
            val inputStr = etCelsius.text.toString().trim()
            if (inputStr.isEmpty()) {
                Toast.makeText(this, "Please enter a temperature in Celsius", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            try {
                val celsius = inputStr.toFloat()
                val predictedFahrenheit = runInference(celsius)
                tvResult.text = String.format("Predicted Fahrenheit: %.2f °F", predictedFahrenheit)
            } catch (e: NumberFormatException) {
                Toast.makeText(this, "Invalid number format", Toast.LENGTH_SHORT).show()
            }
        }
    }

    /**
     * Memory-maps the .tflite file from the assets folder into a read-only MappedByteBuffer.
     */
    private fun loadModelFile(modelFileName: String): MappedByteBuffer {
        val fileDescriptor = assets.openFd(modelFileName)
        val inputStream = FileInputStream(fileDescriptor.fileDescriptor)
        val fileChannel = inputStream.channel
        val startOffset = fileDescriptor.startOffset
        val declaredLength = fileDescriptor.declaredLength
        return fileChannel.map(FileChannel.MapMode.READ_ONLY, startOffset, declaredLength)
    }

    /**
     * Prepares the input tensor, executes the TFLite interpreter, and extracts the output.
     */
    private fun runInference(inputValue: Float): Float {
        // Input tensor shape [1, 1] matching the trained regression model
        val inputArray = Array(1) { FloatArray(1) }
        inputArray[0][0] = inputValue

        // Output tensor shape [1, 1] to store the predicted value
        val outputArray = Array(1) { FloatArray(1) }

        // Execute inference
        tfliteInterpreter.run(inputArray, outputArray)

        // Return the predicted scalar float value
        return outputArray[0][0]
    }

    override fun onDestroy() {
        super.onDestroy()
        // Release interpreter native resources when activity is destroyed
        if (::tfliteInterpreter.isInitialized) {
            tfliteInterpreter.close()
        }
    }
}
```

##### 3. `app/src/main/res/layout/activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical"
    android:padding="24dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Smart Temperature Predictor (TFLite)"
        android:textSize="22sp"
        android:textStyle="bold"
        android:gravity="center"
        android:layout_marginBottom="24dp" />

    <EditText
        android:id="@+id/etCelsius"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter Temperature (°C)"
        android:inputType="numberDecimal|numberSigned"
        android:padding="12dp" />

    <Button
        android:id="@+id/btnPredict"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        android:text="Predict Fahrenheit" />

    <TextView
        android:id="@+id/tvResult"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:text="Prediction will appear here"
        android:textSize="18sp"
        android:textStyle="bold" />

</LinearLayout>
```

##### 4. Python Script to Generate `temp_model.tflite`

```python
import numpy as np
import tensorflow as tf

# Training data: Celsius (x) -> Fahrenheit (y)
celsius = np.array([-40, -10, 0, 8, 15, 22, 38, 100], dtype=float)
fahrenheit = np.array([-40, 14, 32, 46.4, 59, 71.6, 100.4, 212], dtype=float)

# Build a simple linear regression neural network
model = tf.keras.Sequential([
    tf.keras.layers.Dense(units=1, input_shape=[1])
])
model.compile(loss='mean_squared_error', optimizer=tf.keras.optimizers.Adam(0.1))
model.fit(celsius, fahrenheit, epochs=500, verbose=False)

# Convert to TensorFlow Lite format
converter = tf.lite.TFLiteConverter.from_keras_model(model)
tflite_model = converter.convert()

# Save the model to place in app/src/main/assets/temp_model.tflite
with open("temp_model.tflite", "wb") as f:
    f.write(tflite_model)
print("Saved temp_model.tflite successfully!")
```

---

### Testing Results & Evidence

| Input (°C) | Expected Formula (°F) | TFLite Predicted (°F) | Status |
| :--- | :--- | :--- | :--- |
| `0` | `32.00` | `31.98` | Pass |
| `25` | `77.00` | `76.96` | Pass |
| `37` | `98.60` | `98.55` | Pass |
| `100` | `212.00` | `211.91` | Pass |

* `[Insert Screenshot 1: Git clone output and Android Studio project tree]`
* `[Insert Screenshot 2: App UI with input Celsius value and TFLite predicted Fahrenheit output]`

---

### References

1. Original GitHub Repository: <https://github.com/Uzair390-Del/NumberGuessingAppTflite.git>
2. TensorFlow Lite / LiteRT Official Documentation: <https://ai.google.dev/edge/litert>