🚨 Crime Data Inquiry & Display Master

An interactive web application built with Streamlit for exploring, filtering, and visualizing crime record datasets. This tool provides deep insights through over 20 different visualizations, ranging from temporal trends to geographical comparisons.

🌟 Features

Interactive CSV Upload: Upload any crime dataset in CSV format.

Dynamic Sidebar Filters: Filter data by State, City, and Crime Type in real-time.

Comprehensive Visualizations (20+ Graphs):

Trend Analysis: Monthly trends and cumulative crime volume.

Geographic Insights: Top 10 States and Cities by crime volume.

Statistical Breakdowns: Case status distribution, victim counts, and heatmaps.

Tabular Summaries: Descriptive statistics and lists of high-impact incidents.

Data Export:

Download filtered datasets as CSV.

Generate a simple PDF report of the filtered results.

🛠️ Installation & Setup

Clone the repository:

git clone <your-repo-url>
cd <repo-folder>


Install Dependencies:
Ensure you have Python installed, then run:

pip install streamlit pandas plotly reportlab numpy


Run the Application:

streamlit run app.py


📊 Data Requirements

To utilize all visualization features, your CSV file should contain the following columns:

Crime_ID: Unique identifier for the incident.

State: The state where the crime occurred.

City: The city where the crime occurred.

Crime_Type: The category of the crime.

Date: The date of the incident (YYYY-MM-DD).

Victims: Numerical count of victims.

Status: Current status of the case (e.g., Open, Closed, Pending).

🚀 Usage

Launch the app and upload your CSV file.

Use the Sidebar to filter for specific regions or crime categories.

Scroll through the Visual Representations section to view automatically generated charts.

Use the buttons at the bottom to export your filtered data for further reporting.

📄 License

This project is open-source. Feel free to modify and adapt it for your specific data needs.
