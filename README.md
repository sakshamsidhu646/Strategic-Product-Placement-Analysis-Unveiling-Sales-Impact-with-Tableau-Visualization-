# Strategic Product Positioning Analysis System

A comprehensive data analytics web application built with Python Flask, Bootstrap, and Tableau to analyze the relationship between product positioning, sales performance, and consumer behavior.

## Features
- **Data Upload**: Interface to upload CSV datasets for new analyses.
- **Interactive Dashboards**: Seamlessly integrates Tableau Public dashboards to visualize product performance across categories and store locations.
- **Data Story**: Embeds a Tableau Story guiding through actionable insights layer by layer.
- **Modern UI**: Built with Bootstrap 5, FontAwesome, and custom CSS animations for a premium user experience.
- **Responsive Design**: Works on Desktop, Tablet, and Mobile.

## Installation

### Prerequisites
- Python 3.8+
- pip (Python package manager)
- A Tableau Public account (for final integration)

### Setup Instructions

1. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the Application**
   ```bash
   python app.py
   ```

3. **Open the App**
   Navigate to `http://127.0.0.1:5000` in your web browser.

## Next Steps: Tableau Integration
To complete the system, you must create the Tableau visualization and embed it into the application.
1. Use the provided dataset (or upload your own).
2. Follow the `tableau_instructions.md` (to be created based on your data) to generate the Tableau Dashboards and Story.
3. Publish them to Tableau Public.
4. Copy the embed codes from Tableau Public.
5. Paste the embed code for the dashboard into `templates/dashboard.html`.
6. Paste the embed code for the story into `templates/story.html`.
7. Refresh the web application.

## Directory Structure
- `/app.py` - Main Flask application routing logic
- `/templates/` - HTML templates (Base, Index, About, Upload, etc.)
- `/static/css/` - Custom stylesheets
- `/static/js/` - Frontend interactivity
- `/uploads/` - Directory where uploaded CSV datasets are stored
