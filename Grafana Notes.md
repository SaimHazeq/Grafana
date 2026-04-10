## **What is Grafana?**

Grafana is an **open-source visualization and analytics platform** used to create **dashboards** from Prometheus and other data sources.

### **Key Features**

✅ **Connects to multiple data sources** (Prometheus, MySQL, Elasticsearch, AWS CloudWatch).

✅ **Custom dashboards** with graphs, tables, and heatmaps.

✅ **Alerts & notifications** via Slack, PagerDuty, Email.

✅ **User authentication & permissions**.

---

## **Components of Grafana**

### **1. Data Sources**

Grafana supports **Prometheus, InfluxDB, MySQL, PostgreSQL, AWS CloudWatch, etc.**

**Add Prometheus as Data Source in Grafana:**
1️⃣ Go to **Configuration → Data Sources → Add Data Source**

2️⃣ Select **Prometheus**

3️⃣ Enter URL: `http://prometheus-kube-prometheus-prometheus.monitoring.svc:9090`

4️⃣ Click **Save & Test**

---

### **2. Dashboards & Panels**

🔹 **Dashboards** → Collection of **Panels**

🔹 **Panels** → Display **Graphs, Gauges, Tables, Heatmaps**

🔹 **Templates** → Dynamic queries with dropdowns

Example Query in Grafana:

```

rate(node_cpu_seconds_total{mode="idle"}[5m])

```

🔹 Displays CPU usage over time.

---

### **3. Alerting in Grafana**

Grafana can trigger **alerts** and send notifications.

✅ **Set Alert Conditions** → E.g., CPU usage > 80%

✅ **Alert Destinations** → Email, Slack, PagerDuty

✅ **Alert Rules** → Define conditions and thresholds

---

## **Prometheus vs. Grafana: What's the Difference?**

| Feature | **Prometheus** | **Grafana** |
| --- | --- | --- |
| Purpose | **Monitoring & Alerting** | **Visualization & Dashboards** |
| Data Storage | **Time-series DB** | **Queries data sources** |
| Query Language | **PromQL** | **Uses PromQL, SQL, etc.** |
| Alerts | **Yes (Alertmanager)** | **Yes (Built-in Alerts)** |
| UI | **Basic Graphs** | **Rich & Custom Dashboards** |

---

## **Final Architecture of Prometheus + Grafana**

1️⃣ **Prometheus Server** scrapes metrics.

2️⃣ **Exporters** expose system/app metrics.

3️⃣ **Alertmanager** sends alerts.

4️⃣ **Grafana** visualizes Prometheus data.

5️⃣ **Kubernetes Service Discovery** automatically finds new targets.

---

## **Conclusion**

✅ **Prometheus** is a monitoring and alerting system.

✅ **Grafana** is a visualization tool for Prometheus and other data sources.

✅ **Exporters** help collect metrics from various systems.

✅ **Alertmanager** handles Prometheus alerts.
