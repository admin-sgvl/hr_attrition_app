# 🛡️ HR Attrition Early Warning System

A predictive Human Resources tool designed to identify "Flight Risks" and understand the underlying drivers of employee turnover. By moving from reactive exit interviews to proactive retention, companies can save significant costs associated with recruitment and training.

## 🚀 Key Features
- **Predictive Risk Scoring:** Uses a **Random Forest Classifier** to assign a 0-100% "Risk Score" to every current employee.
- **Turnover Driver Analysis:** Automatically identifies which factors (e.g., Overtime, Monthly Income, Distance from Home) are most heavily influencing employees to leave.
- **Watchlist Generation:** Generates a real-time list of high-performing employees who show patterns similar to previous departures.
- **What-If Simulation:** A sidebar interface that allows managers to simulate how changes (like a salary increase or reduced overtime) might impact an individual's risk score.

---

## 📂 Data Requirements
To train the model, upload a CSV file with historical employee records. The dataset **must** include an 'Attrition' column for the model to learn from.

| Column | Description | Format Example |
| :--- | :--- | :--- |
| `EmployeeID` | Unique identifier for the staff member | `EMP-1001` |
| `Attrition` | **Target Column:** Whether they left (1) or stayed (0) | `1` or `0` |
| `Age` | Current age of the employee | `34` |
| `MonthlyIncome` | Total gross monthly pay | `6500` |
| `Overtime` | Whether they work extra hours | `1` (Yes) or `0` (No) |
| `YearsAtCompany` | Total tenure | `5` |
| `Department` | The functional area | `Sales`, `R&D`, `HR` |

---

## 📉 Why Predict Attrition?
Employee turnover is one of the most hidden costs in business. Replacing an employee typically costs:
* **Entry Level:** 30-50% of annual salary.
* **Mid-Level:** 150% of annual salary.
* **Specialized/High-Level:** Up to 400% of annual salary.

This tool allows HR to intervene **3–6 months** before a resignation letter is submitted, protecting the company's intellectual property and team morale.

---

## 🛠️ Quick Start
1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt

### Developed by: SG Venture Consulting's Data Science Team

### Principal Consultant: Patrick Oh
