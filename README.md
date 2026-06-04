# Indian Stock Market Reader Streamlit V4

Repository name:

indian-stock-market-reader-streamlit-v4

This is the corrected V4 version.

## Fixed Error

This version fixes:

NameError: name 'run' is not defined

The error happened because one old line still checked:

if not run:

But the chatbot-fixed version now uses Streamlit session state:

st.session_state.analysis_started

This corrected file removes the old dependency and adds a defensive fallback.

## Features

- Indian stock names
- Preset portfolios
- Sector-based stock selection
- Manual searchable stock dropdown
- Custom NSE ticker input
- Portfolio optimization
- Backtesting
- Random Forest prediction
- Working chatbot assistant
- Chat history
- Quick chatbot questions
- Reset analysis and chat button

## Repository Structure

Upload these files to the root of your GitHub repository:

indian-stock-market-reader-streamlit-v4/
├── streamlit_app.py
├── requirements.txt
└── README.md

## Streamlit Cloud Settings

Main file path:

streamlit_app.py

## After Uploading

Go to Streamlit Cloud:

Manage app → Clear cache and reboot

## Disclaimer

This application is for educational use only. It is not financial advice.
