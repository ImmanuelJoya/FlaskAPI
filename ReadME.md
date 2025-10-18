# Travel Destinations API

## Overview
This is a Flask-based RESTful API for managing travel destinations. It allows users to create, read, update, and delete (CRUD) destination records stored in a SQLite database using SQLAlchemy as the ORM. Each destination includes an ID, name, country, and rating.

## Features
- Retrieve all destinations or a specific destination by ID
- Add new destinations
- Update existing destinations
- Delete destinations
- SQLite database for persistent storage
- JSON-based API responses

## Prerequisites
- Python 3.6+
- pip (Python package manager)

## Installation
1. **Clone the repository or download the code**:
   ```bash
   git clone <repository-url>
   cd <repository-directory>

## Create a virtual environment (optional but recommended):
```bash
py3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

## Install dependencies:
```bash
pip install flask flask-sqlalchemy
```

## Run the application
```bash
py main.py
```

The API ought to be available at http://127.0.0.1:5000.