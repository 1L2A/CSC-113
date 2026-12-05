# CSC-113 — Market Invoice Management System

A Java Swing desktop application for managing supermarket/market invoices, products, and customer receipts, developed as a **CSC-113** course project.

## Features

- **Product Hierarchy (OOP):** Abstract `Product` base class (`productName`, `price`, `quant`, and abstract `calculatePrice()`) extended by `Food` and `Care` product types.
- **Invoice Management:** `Invoice` (`Serializable`) models a customer's basket with customer name, phone number, and up to 100 `Product` items.
- **Data Persistence:** `market` manages the collection of invoices (`Allinvoices`) and handles reading/writing invoice records via Java serialization (`java.io`).
- **Java Swing GUI:** Multi-frame interface (`TestGui`, `InvFrame`, `DisplayInvForm`, `listFrame`, `printFrame`) to create, display, list, and print invoices.
- **Quantity Validation:** Includes `NegativQuantity` handling for invalid quantity inputs.

## Tech Stack

- **Language:** Java (Java SE)
- **GUI Framework:** Java Swing (`javax.swing`)
- **Persistence:** Java Object Serialization (`java.io.Serializable`)
- **IDE Configuration:** Eclipse Java Project (`.project`, `.classpath`)

## Project Structure

```text
CSC-113/
├── README.md
├── .project
├── GROUB/                          # Secondary Eclipse project skeleton
└── project_csc/                    # Main Eclipse Java project
    ├── .classpath
    ├── .project
    ├── .gitignore
    ├── .settings/
    └── src/
        ├── module-info.java
        ├── NegativQuantity         # (Missing .java extension)
        └── project_csc/
            ├── Product.java        # Abstract base product class
            ├── Food.java           # Food product subclass
            ├── Care.java           # Care product subclass
            ├── Invoice.java        # Serializable customer invoice
            ├── market.java         # Invoice collection & file I/O
            ├── Test.java           # Application entry point (main)
            ├── TestGui.java        # Main JFrame window
            ├── InvFrame.java       # Invoice creation frame
            ├── DisplayInvForm      # (Missing .java extension)
            ├── listFrame           # (Missing .java extension)
            └── printFrame          # (Missing .java extension)
