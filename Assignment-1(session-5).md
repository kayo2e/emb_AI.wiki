## 1. Process of collecting raw IMU data

1. **Environment Setup:**
    - The SD card was formatted and prepared using a computer (or Raspberry Pi).
    - The **Arduino IDE** was configured on a laptop with the necessary libraries
    - (M5Unified, SD).
    
2. **Code Compilation & Upload:**
    - The provided .ino source code was compiled in the Arduino IDE to ensure no syntax errors.
    - The laptop was connected to the **M5Core2 device** via USB, and the firmware was uploaded.
    
3. **Hardware Assembly:**
    - The prepared SD card was inserted into the M5Core2's microSD slot to enable local data logging.
    
4. **Data Collection Procedure:**
    - The device was powered on, and the IMU was initialized.
    - A **Serial connection** was established between the laptop and the device.
    - Data collection was toggled by sending the **'s' key** through the Serial Monitor.
    
5. **Data Retrieval:**
    - After recording, the SD card was removed and plugged back into the laptop to retrieve the raw_imu_log.csv file for data analysis.

---

## 2.  Why perform smoothing, filtering of raw IMU data?

**1. Noise Reduction** 

**Problem:** IMU sensors are affected by electrical interference and mechanical vibrations, causing the data to fluctuate even when the device is still.

**Solution:** Filtering (like a Low-pass filter) removes these high-frequency jitters, leaving only the actual movement data.

**2. Bias Drift Compensation** 

**Problem:** Gyroscopes have a "drift" issue where small errors accumulate over time, making the device think it’s rotating when it’s not.

**Solution:** Smoothing and sensor fusion (combining accel + gyro) help correct this cumulative error for better long-term accuracy.

**3. Improving Feature Extraction** 

**Problem:** If the data is too jagged (spiky), it is difficult for machine learning models or algorithms to recognize patterns (like walking vs. running).

**Solution:** Smoothing helps the algorithm focus on the "shape" of the movement rather than the random spikes.

---

## 3. What is preformed in feature extraction?

Feature extraction is the process of converting raw, filtered IMU signals into a representative set of numerical values (features) that describe the characteristics of a movement. This is typically done across three domains:

**1. Time-Domain Features**

These features describe how the signal changes over time using statistical methods:

- **Mean:** Represents the overall intensity or orientation of the movement.
- **Standard Deviation:** Measures the variability; helps distinguish between static and dynamic activities.
- **Min/Max Values:** Identify the range and peaks of the motion.
- **Zero-Crossing Rate:** Counts how many times the signal crosses the zero axis, indicating the frequency of motion.

**2. Frequency-Domain Features**

These features use **Fast Fourier Transform (FFT)** to analyze repetitive patterns or periodicity:

- **Dominant Frequency:** Identifies the primary rhythm of an activity (e.g., step frequency in walking).
- **Spectral Energy:** Measures the intensity of the signal within specific frequency bands.

**3. Signal Correlation**

- **Cross-correlation:** Analyzes the relationship between the X, Y, and Z axes to understand how the device moves or rotates in 3D space.

---

## 4. Comment on the analysis performed? Use and need?

**1. On Smoothing and Filtering: "The Foundation of Reliability"**

In my opinion, smoothing and filtering are not just optional preprocessing steps but the **foundation of data reliability**. During the experiment, I observed that raw IMU data is extremely sensitive to even minor external vibrations or electrical noise. Without these steps, the "true signal" of the movement would be buried under "noise." This taught me that the quality of any analysis or AI model depends entirely on how well we clean the data at the source.

**2. On Feature Extraction: "Bridging the Gap Between Math and Movement"**

I believe feature extraction is the most critical stage where **raw numbers turn into human-understandable information**. While raw data is just a sequence of coordinates, features like "Mean" or "Dominant Frequency" actually tell us a story—whether a person is walking, jumping, or standing still. It is the process of "data distillation" that allows us to focus on the essential patterns while ignoring the redundant details.

**3. Conclusion on Utility and Necessity**

From a practical standpoint, this entire analysis pipeline is **essential for Edge Computing**. By performing filtering and feature extraction, we can:

- **Enhance Accuracy:** Minimize errors caused by sensor drift.
- **Increase Efficiency:** Reduce the amount of data the system needs to process, which saves battery and memory on small devices like the M5Core2.
- **Enable Intelligence:** Provide high-quality inputs for Machine Learning models to recognize complex human activities in real-time.