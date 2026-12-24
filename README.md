# Egypt Food Delivery Data Warehouse

An end-to-end Medallion data warehouse built with **SQL Server, SSIS and Power BI** on 100,000 Talabat-style Egyptian food delivery orders.

## About the project

This project turns a raw CSV of food delivery orders into a star schema that can answer business questions: how much revenue comes in, how long deliveries take, how often orders are cancelled, and how sales differ by item, city and payment method.

![Dashboard home page](images/03-dashboard-home.png)

The home page shows the four headline figures, links the two analysis areas and summarizes the data's path from CSV to dashboard.

## Highlights

| Total orders | Total revenue | Avg delivery time | Cancellation rate |
|---|---|---|---|
| 100K | 26.89M | 37.52 min | ~10% |

## Architecture

```mermaid
flowchart LR
    A[Raw CSV<br/>100K orders] -->|SSIS truncate and load| B[Bronze<br/>StagingDB.dbo.Stg_Orders]
    B -->|SSIS| C[Silver<br/>DW_Delivery dimensions]
    B -->|Derived DateKey + Lookups| D[Gold<br/>FactOrderDelivery]
    C --> D
    D --> E[Power BI<br/>3 pages]
    C --> E
```

| Layer | Database | Contents |
|---|---|---|
| Bronze | `StagingDB` | Raw orders, truncated and reloaded from the CSV |
| Silver | `DW_Delivery` | DimDate, DimCity, DimPayment, DimTraffic, DimVehicle, DimOrderStatus, DimCustomer, DimRestaurant, DimDriver, DimItem |
| Gold | `DW_Delivery` | FactOrderDelivery, keyed to the dimensions |

## ETL pipeline (SSIS)

### Step 1: Control flow

![SSIS control flow](images/01-ssis-control-flow.png)

The package runs its tasks in order, each starting only after the previous one succeeds:

1. **Truncate and load Bronze.** The staging table is emptied and reloaded from the CSV file.
2. **Fill DimDate.** A SQL task builds the calendar dimension.
3. **Load the other dimensions.** City, payment, traffic, vehicle, order status, customer, restaurant, driver and item each have their own data flow.
4. **Load the fact table.** This runs last, because it needs the dimension keys.

### Step 2: Fact table load

![SSIS data flow](images/02-ssis-data-flow.png)

- **OLE DB Source** reads the 100,000 staged orders.
- **Derived Column** builds the date key.
- **Lookups** replace descriptive values and source IDs with dimension keys.
- **OLE DB Destination** writes to FactOrderDelivery. All 100,000 rows passed through the match outputs.

## Dashboard (Power BI)

### Operations and logistics

![Operations page](images/04-dashboard-operations.png)

This page is about delivery performance. It can be filtered by date and traffic level.

- **Order status:** about 85K orders were delivered and 10K cancelled, with the rest in transit.
- **Traffic and vehicle type:** average delivery time stays close to 37.5 minutes in every group.
- **Payment method:** cancellation rates are close to 10% for cash, wallet and credit card.
- **Drivers:** the table ranks drivers by lowest cancellation rate.

### Sales and market insights

![Sales page](images/05-dashboard-sales.png)

This page is about revenue. It can be filtered by item, payment method and city.

- **Totals:** 26.89M in revenue from 100K orders and 299K items.
- **Payment methods:** revenue splits almost equally, with cash slightly ahead at 33.5%.
- **Daily trend:** revenue holds near 1.8M per day, with lower values on the first and last days.
- **Items and cities:** revenue is spread evenly, with no single item or city dominating.
- **Restaurants:** the table lists restaurants by average delivery time, longest first.

## Repository structure

| Path | Contents |
|---|---|
| `DeliveryDW_ETL/` | SSIS project |
| `DeliveryDW_ETL.sln` | Visual Studio solution |
| `images/` | Screenshots used in this README |

## How to run

1. Create the `StagingDB` and `DW_Delivery` databases and their tables in SQL Server.
2. Open the `DeliveryDW_ETL` solution in Visual Studio with the SSIS extension.
3. Point the two database connections and the flat file connection to your server and CSV.
4. Run `Package.dtsx`.
5. Open the Power BI report, update the data source and refresh.

## Tools

SQL Server · SSIS · Visual Studio · Power BI

## Note

This is a portfolio project. It is not affiliated with or endorsed by Talabat.
