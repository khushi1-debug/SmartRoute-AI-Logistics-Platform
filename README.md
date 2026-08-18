# 🚚 SmartRoute – AI-Powered Logistics Orchestration Platform

An intelligent, end-to-end logistics platform engineered for automated order management, dynamic driver allocation, real-time fleet tracking, and ML-driven delivery delay predictions.

---

## 📌 Key Features

* **Dynamic Route Optimization:** Calculates optimal multi-stop delivery sequences to reduce transit time and operational costs.
* **Automated Driver Allocation:** Matches orders to available drivers based on proximity, vehicle capacity, and real-time workload.
* **Real-Time Fleet Tracking & Dynamic ETA:** Live trip status monitoring with continuous ETA recalibration.
* **ML-Powered Delay & SLA-Risk Prediction:** Predictive service built to analyze traffic, weather, and historical trip data to preemptively flag SLA violations.
* **Interactive Operations Dashboard:** Centralized interface for fleet operators and dispatch managers to oversee logistics workflows.

---

## 🛠 Tech Stack

* **Backend Core:** Java, Spring Boot, REST APIs, Hibernate / JPA
* **AI/ML Engine:** Python, FastAPI, Scikit-learn, Pandas, NumPy
* **Frontend:** React.js, Tailwind CSS, Axios
* **Database:** MySQL
* **Tools & Testing:** Git, GitHub, Postman, Maven

---

## 🏗 System Architecture

```text
[ React.js Frontend Dashboard ]
               │
               ▼ (REST API / JSON)
[ Spring Boot Core Backend ] ──────────────► [ MySQL Database ]
               │
               ▼ (Microservice Request)
[ FastAPI ML Prediction Engine ]
