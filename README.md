# SL.VTGTHRIFT — Garment Inventory & Point-of-Sale System

## Folder Contents
- `ThriftInventorySystem.java` — Main Java Swing application covering inventory management, multi-item POS checkout, CSV persistence, and basic receipts (with optional printing/receipt image hooks).
- `inventory_data.csv` — Starter CSV data file for inventory items (`id,name,category,quantity,price`).
- `sales_history.csv` — Starter CSV file for sales history (`transactionId,date,grandTotal,itemCount`).

## Quick Run Instructions
1. Open a terminal inside the `ThriftInventorySystem` folder.
2. Compile:
   ```bash
   javac ThriftInventorySystem.java
   ```
3. Run:
   ```bash
   java ThriftInventorySystem
   ```

## Notes
- Receipt printing is optional at checkout; advanced printing and receipt images remain optional/configurable.
- Item editing is not included in the current build (adding items and automatic stock adjustments during cart/checkout actions are supported).
