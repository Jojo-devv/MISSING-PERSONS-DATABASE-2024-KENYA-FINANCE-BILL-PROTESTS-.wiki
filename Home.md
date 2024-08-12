---

# [Missing In Kenya](https://lostinkenya.org) Wiki!

## Introduction

Welcome to the **[Missing Persons Database 2024](https://lostinkenya.org)** wiki! This documentation provides an overview of the web application designed to track and manage missing persons reported during the 2024 Kenya Finance Bill protests. Here, you'll find information about the web app’s features, installation instructions, and other important details.

## Overview

The **[Missing Persons Database 2024](https://lostinkenya.org)** is a web application developed to facilitate the reporting, tracking, and management of missing persons related to the protests in Kenya. The application aims to provide an efficient platform for registering reports, searching for missing individuals, and offering support to affected families.

### Key Features

1. **Reporting Missing Persons**
   - Users can submit reports about missing individuals, including personal details, photos, and last known locations.
   - **USSD Reporting**: Users can report missing persons via USSD codes, making it accessible even from basic mobile phones.
   - **WhatsApp Reporting**: Integration with WhatsApp allows users to report missing persons and query information directly through chat.

2. **Search Functionality**
   - A robust search feature allows users to find missing persons based on various criteria such as name, age, or location.

3. **Database Management**
   - Admins can manage the database of missing persons, update records, and ensure data accuracy.

4. **Public Interface**
   - An accessible public interface enables users to view and search for missing persons without the need for an account.

5. **Admin Dashboard**
   - Admins have access to a comprehensive dashboard for managing reports, reviewing submissions, and generating statistics.

6. **Responsive Design**
   - The web app is designed to be mobile-friendly and responsive, ensuring usability across various devices.

## Installation Instructions

Follow these steps to set up the Missing Persons Database web application:

### Prerequisites

- **Python 3.8+**: Ensure you have Python installed on your system.
- **PostgreSQL**: Required for the database.
- **Virtual Environment**: It’s recommended to use a virtual environment to manage dependencies.

### Step-by-Step Installation

1. **Clone the Repository**

   ```bash
   git clone https://github.com/mutheujoy/missing-persons-database-2024.git
   cd missing-persons-database-2024
   ```

2. **Create and Activate a Virtual Environment**

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. **Install Dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set Up the Database**

   - Update your database configuration in `config.py` with your PostgreSQL credentials.
   - Run the database migrations to set up the necessary tables:

     ```bash
     flask db upgrade
     ```

5. **Run the Application**

   ```bash
   flask run
   ```

   The web application will start, and you can access it at `http://127.0.0.1:5000`.

## Usage

- **Reporting a Missing Person**: Navigate to the reporting page, fill out the form, and submit it.
- **USSD Reporting**: Use the provided USSD codes to report missing persons from your mobile phone.
- **WhatsApp Reporting**: Send a message to the designated WhatsApp number to report missing persons or query information.
- **Searching for Missing Persons**: Use the search bar to find individuals based on the available filters.
- **Admin Functions**: Access the admin dashboard for management tasks.

## Contribution

Contributions to the project are welcome. If you’d like to contribute, please follow these guidelines:

- Fork the repository and create a new branch.
- Make your changes and test thoroughly.
- Submit a pull request with a detailed description of your changes.

Learn more about how to contribute and follow the guidelines elaborated in [CONTRIBUTION.md](/mutheujoy/MISSING-PERSONS-DATABASE-2024-KENYA-FINANCE-BILL-PROTESTS/CONTRIBUTION.md)

## Contact

For any questions or support, please contact:

- **Project Maintainer**: D. K
- **Email**: [Contact](owuordovel@gmail.com)

Thank you for using and contributing to the Missing Persons Database 2024!

---