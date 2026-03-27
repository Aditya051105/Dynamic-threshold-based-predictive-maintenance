
# 🔧 Dynamic Threshold Predictive Maintenance System

## 📌 What is this project?

This project is about predicting machine problems before they actually happen.

Machines have sensors (like temperature, vibration, etc.).
This system reads that data and tries to detect when something is going wrong.

Instead of using fixed limits, this project uses a **dynamic threshold**, which changes based on data.

---

## 🎯 Why I made this project

In real life:

* Fixed limits don’t work properly
* Machines behave differently at different times
* Many systems give false alerts

So, I am trying to build a simple system that:

* Adjusts automatically
* Gives fewer false alerts
* Is easy to understand

---

## ⚙️ How this project works (Simple Flow)

1. Take sensor data (temperature, vibration, etc.)
2. Clean the data (remove noise, fix missing values)
3. Calculate average behavior of machine
4. Create a threshold based on data
5. If new data crosses threshold → anomaly
6. If anomaly continues → alert

---

## 🧠 Main Concept (Important)

Instead of fixed value like:
“Alert if temperature > 50”

I use:

```
threshold = mean + k * std
```

So threshold changes automatically based on machine behavior.

---

## 🏗️ Planned Architecture (Simple)

* Data Input
* Data Cleaning
* Feature Calculation
* Dynamic Threshold
* Anomaly Detection
* Alert System

---

## 🔥 What makes this project different

* Uses dynamic threshold (not fixed)
* Simple and lightweight
* Can work without failure data
* Easy to understand and implement

---

## ⚠️ Current Status

Project is under development.
Right now I am working on:

* Data processing
* Threshold logic

---

## 🚀 Future Improvements

* Add multiple sensors together
* Make better alert system
* Add simple dashboard
* Try ML models like Isolation Forest

---

## 🛠 Tools I will use

* Python
* Pandas
* NumPy
* Matplotlib

---

## 📊 Example Idea

If vibration is normally around 2–3
and suddenly it becomes 6–7

System will detect it as abnormal and give alert.

---

## 🙌 Final Note

This project is focused on solving a real problem using simple logic instead of complex models.
