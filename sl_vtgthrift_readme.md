# SL.VTGTHRIFT: Garment Inventory & Point-of-Sale System

Welcome to **SL.VTGTHRIFT**, a desktop Java Swing application built to help manage vintage and thrift garment inventory, process multi-item sales, save data to CSV files, and generate clear basic receipts.

---

## What This Project Does

The app is organized into three main tabs so store tasks stay simple and fast:

1. **Inventory Dashboard**
   - **Summary Cards:** Shows **Total Units**, **Valuation (P)**, and **Low Stock Alerts** (items with stock at or below `3` units).
   - **Inventory Table:** Displays each garment's **Category**, **Item ID**, **Name**, **Qty**, and **Price (P)**.
   - **Add Item Form:** Lets you add new items by entering **ID**, **Name**, **Cat** (`Shirts`, `Shorts`, `Pants`, `Jackets`, `Dresses`, `Accessories`), **Qty**, and **Price**.
   - **Bulk / Multi-Unit Entry:** To enter multiple pieces of the same garment type at once, type the total piece count into the **Qty** field when adding the item.

2. **Multi-Item POS System**
   - **Add to Cart:** Select an available in-stock item, enter the **Qty** being bought, and add it to the shopping cart. If you add the same item again, the cart merges the quantities into one row.
   - **Stock Handling:** Adding items to the cart reserves/deducts stock immediately, and clicking **Remove Selected** returns those units back to inventory.
   - **Checkout & Basic Receipt:** Confirming checkout records the sale, updates inventory and sales CSV files, displays a formatted **Basic Receipt**, and keeps printing optional.

3. **Sales Reports**
   - Lists completed transactions with **TX ID**, **DATE**, **ITEMS COUNT**, and **GRAND TOTAL (P)**, along with an **OVERALL TOTAL** row at the bottom.

---

## Included, Optional, and Not Included Features

- **Prioritized & Included:** Inventory tracking, multi-item POS checkout, CSV storage (`inventory_data.csv` and `sales_history.csv`), and basic receipts.
- **Optional:** Receipt printing at checkout is optional (and advanced printing / receipt image hooks are configurable and kept secondary to core POS and basic receipts).
- **Item Editing Status:** Direct editing of existing item details in the Inventory Dashboard is **not included** in the current version (new items can be added, and stock adjusts automatically through cart/checkout actions).

---

## CSV Data Files

The application stores data locally in the same folder as `ThriftInventorySystem.java`:

- `inventory_data.csv` — Stores saved inventory items (`id,name,category,quantity,price`) and supports escaped commas/quotes in item names and categories.
- `sales_history.csv` — Stores recorded sales (`transactionId,date,grandTotal,itemCount`) so sales history persists across restarts.

---

## How to Compile and Run

Make sure you have a Java JDK installed (Java 8 or newer):

1. Open a terminal or command prompt inside the project folder containing `ThriftInventorySystem.java`.
2. Compile the program:
   ```bash
   javac ThriftInventorySystem.java
   ```
3. Run the application:
   ```bash
   java ThriftInventorySystem
   ```