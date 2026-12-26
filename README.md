# EDA-Project
📊 EDA Insight — Automated Exploratory Data Analysis Platform

EDA Insight is a full-stack web application designed to automate the Exploratory Data Analysis (EDA) workflow. Users can upload raw CSV or Excel datasets to automatically inspect column statistics, clean missing values, standardize features, generate interactive visualizations, uncover rule-based insights, and export comprehensive HTML/PDF reports.

🚀 Key Features

• User Authentication: Secure Sign Up and Sign In flows with session-based dataset management.
• Dataset Upload: Seamless drag-and-drop or file selection support for .csv and Excel files.
• Automated Data Summary: Instant overview of total rows, columns, data types (int64, str, etc.), and summary statistics (Mean, Median, Variance).
• Interactive Data Cleaning Pipeline:
	• Missing Value Imputation: Impute with Mean, Median, Mode, or Drop Rows.
	• Feature Scaling: Normalize data using methods like Z-Score Standardization.
	• Before & After Tracking: Real-time verification of dataset dimensions post-cleaning.
• Visualization Engine: Dynamic plot generation (e.g., Histograms with KDE curves) across selected dataset columns.
• Automated Insights: Rule-based anomaly and distribution detection (e.g., flagging heavily right-skewed columns and potential outliers).
• One-Click Reporting: Compiles all summaries, cleaning steps, charts, and insights into a downloadable/printable HTML & PDF report.
• Session-Based Privacy: Datasets are processed for the active session and destroyed upon logout or expiry.

🛠️ Tech Stack

• Frontend: React, Vite, Tailwind CSS
• Backend: Python, FastAPI
• Data Processing & Visualization: Pandas, NumPy, Matplotlib / Seaborn / Plotly

⚙️ Local Setup & Installation


1. Clone the Repository

bash
git clone https://github.com/Prakash190/EDA-Project.git
cd EDA-Project
Use code with caution.

2. Backend Setup (FastAPI)

bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
Use code with caution.

3. Frontend Setup (React + Vite)

bash
cd frontend
npm install
npm run dev
Use code with caution.
Open http://localhost:5173 in your browser to start using EDA Insight.

📸 Screenshots

(Add your uploaded screenshots here inside a /screenshots folder in your repo)
• Landing Page & Features
• Data Summary & Statistics
• Data Cleaning Pipeline
• Visualization Engine & Automated Insights

👨‍💻 Author

Prakash Hariba Ekatpure
• Location: Pune, Maharashtra, India
• Email: prakashekatpure45@gmail.com
• GitHub: @Prakash190
