# Environment Setup

This document provides instructions for setting up the development environment required to contribute to the **libreerp-database** project. It includes the necessary software, recommended versions, and installation steps.

---

## 1. Required Software

To work with this repository, the following tools must be installed:

###  SQL Server
- **Recommended Version:** Microsoft SQL Server 2019 or later
- **Edition:** Developer Edition (free for development and testing purposes)
- **Download:** https://www.microsoft.com/en-us/sql-server/sql-server-downloads

### SQL Server Management Studio (SSMS)
- **Recommended Version:** SSMS 18.12 or later
- **Purpose:** GUI for managing SQL Server databases
- **Download:** https://learn.microsoft.com/en-us/sql/ssms/download-ssms

###  Git
- **Recommended Version:** Latest stable version
- **Purpose:** Version control and interaction with the GitHub repository
- **Download:** https://git-scm.com/downloads

---

## 2. Installation Instructions

###  Install SQL Server

1. Download the **SQL Server Developer Edition** installer.
2. Run the installer and choose **Basic** setup unless you require custom configuration.
3. Once installed, note down your **instance name** (default is `MSSQLSERVER`).
4. Enable **Mixed Mode Authentication** (SQL Server + Windows Authentication).
5. Set a strong password for the `sa` user (you will need this later).

###  Install SSMS

1. Download the installer from the official Microsoft link.
2. Run the installer and complete the setup.
3. After installation, launch SSMS and connect to your SQL Server instance using:
   - **Server name:** `localhost` or `localhost\SQLEXPRESS` (depending on your instance)
   - **Authentication:** Use the `sa` account or Windows Authentication

###  Install Git

1. Download the Git installer for your operating system.
2. Follow the setup wizard using the default options unless you require advanced customization.
3. Open a terminal (`cmd`, PowerShell, or Git Bash) and run:
   ```
   git --version
   ```
   to verify installation.

---

## 3. Optional Tools

- **Azure Data Studio** (alternative to SSMS, more lightweight): https://learn.microsoft.com/en-us/sql/azure-data-studio
- **Visual Studio Code** with extensions:
  - SQL Server (for editing .sql files)
  - GitHub Pull Requests and Issues
  - Markdown Preview

---

## 4. Script Execution Order

After cloning the repository, **execute the SQL scripts in the following order** using SSMS or Azure Data Studio:

1. `001_create_tables.sql` – Creates all necessary tables.
2. `002_create_sp.sql` – Creates all stored procedures.
3. `003_insert_initial_data.sql` – Inserts initial configuration and required data.

⚠️ Make sure to follow this order to avoid dependency errors.

---

## 5. Final Notes

- Ensure that SQL Server is **running** before attempting to connect with SSMS.
- You must clone this repository and execute the setup scripts from SSMS or Azure Data Studio.
- For any connection issues, refer to the SQL Server logs or network configuration.

For support, contact:  
📧 brandon.zamora.salazar@outlook.com
