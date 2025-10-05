# 🏥 Healthcare Dashboard

A professional, interactive dashboard built using **Plotly Dash (Python)** to analyze hospital operations, patient outcomes, and resource utilization.

---

## 📊 Features
- KPI tiles: Admissions, Inpatients, Bed Occupancy %, Average LOS, Readmission %, Mortality %
- Time-series admissions chart
- Admissions by department bar chart
- Bed occupancy heatmap (weekday × hour)
- Recent encounters table
- Interactive filters: date range, department, year

---

## 🧰 Tech Stack
- Python 3.9+
- Plotly Dash
- Pandas, NumPy
- Dash Bootstrap Components

---

## ⚙️ Installation

```bash
# Clone the repo
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Create a virtual environment
python -m venv venv
venv\Scripts\activate       # for Windows
# source venv/bin/activate  # for macOS/Linux

# Install dependencies
pip install -r requirements.txt
