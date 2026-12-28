# CLI Inventory Management

A Python command-line application for managing store inventory using SQLAlchemy ORM and SQLite.

## Overview

CLI Inventory Management allows users to import product data from a CSV file, store inventory records in a SQLite database, and manage products through an interactive console menu.

## Features

- Import and clean inventory data from CSV files.
- Store and manage products using SQLAlchemy ORM.
- View product details by ID.
- Add new products through the console menu.
- Convert product prices into cents for storage.
- Track product quantities and last update dates.
- Export inventory records to CSV backups.
- Skip duplicate products during CSV imports.

## Technologies

- Python
- SQLAlchemy
- SQLite
- CSV
- File I/O

## Project Structure

```text
CLIinventory/
├── app.py
├── models.py
├── sqlite_CSV_backup.py
├── sqlite_backup_API.py
├── inventory.csv
├── requirements.txt
├── README.md
└── LICENSE
```

## Installation

Clone the repository:

```bash
git clone https://github.com/gutiluis/CLIinventory.git
cd CLIinventory
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Run the Application

Start the interactive console application:

```bash
python app.py
```

## Usage

The application provides an interactive menu for managing inventory.

Available operations include:

| Option | Description |
|---|---|
| `V` | View a product by ID |
| `A` | Add a new product |
| `B` | Export inventory to a CSV backup |
| `E` | Exit the application |

The initial setup menu also allows you to import an existing inventory CSV, create a new inventory, or continue working with an existing database.

## Data Model

The application uses a SQLAlchemy `Product` model with the following fields:

| Field | Description |
|---|---|
| `id` | Automatically generated primary key |
| `product_name` | Product name |
| `product_quantity` | Available inventory quantity |
| `product_price` | Product price stored in cents |
| `date_updated` | Last update date |

## Input and Output

- **Input:** `inventory.csv`
- **Database:** `inventory.db` (SQLite)
- **Output:** CSV inventory backup files

## License

See the [LICENSE](LICENSE) file for license information.


---

## Contributing

If you are interested in reporting/fixing issues and contributing directly to the code base, please see [CONTRIBUTING.md](https://github.com/gutiluis/.github/blob/main/CONTRIBUTING.md) for more information on what we're looking for and how to get started.

---

## Code of Conduct

By participating in this project, you agree to abide by our [Code of Conduct](https://github.com/gutiluis/.github/blob/main/CODE_OF_CONDUCT.md).

---

## Security Policy

If you discover a security vulnerability, please review our [Security Policy](https://github.com/gutiluis/.github/blob/main/SECURITY.md) for reporting guidelines.

---

## Support

If you run into any issues or have questions, please check our [SUPPORT.md](https://github.com/gutiluis/.github/blob/main/SUPPORT.md) file for guidance, or reach out through one of our community channels below.

---

## Community

Info on reporting bugs, getting help, finding third-party tools and sample apps, and more can be found on our **Community** channels:

- **Slack Workspace:** [technobool.slack.com](https://technobool.slack.com)
- **GitHub Discussions:** [Open a discussion](https://github.com/gutiluis/SQLAlchemy-Inventory/discussions)

---

## License

[MIT LICENSE](LICENSE)
