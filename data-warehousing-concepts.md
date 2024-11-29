# Data Warehousing Concepts

A **data warehouse** is a centralized repository designed to store integrated, historical, and subject-oriented data for analytical and business intelligence purposes. Unlike transactional databases, which focus on day-to-day operations, data warehouses are optimized for querying, reporting, and decision-making.

This section delves deep into the foundational concepts of data warehousing, including data modeling schemas, dimensions and fact tables, normalization, slowly changing dimensions, and more.

---

## What is a Data Warehouse?

### **Definition**
A **data warehouse** is a system used to collect, store, and analyze data from multiple heterogeneous sources. It supports decision-making processes by providing historical and aggregated data in a structured format.

### **Key Characteristics**
1. **Subject-Oriented**: Focuses on specific business areas like sales, finance, or marketing.
2. **Integrated**: Combines data from multiple sources into a unified format.
3. **Non-Volatile**: Data remains unchanged once entered, ensuring consistency for historical analysis.
4. **Time-Variant**: Stores historical data, enabling trend analysis over time.

---

## Why Use a Data Warehouse?

1. **Centralized Data Repository**:
   - Provides a single source of truth for the organization.
   - Reduces data silos by integrating data from multiple systems.

2. **Optimized for Analytics**:
   - Data is pre-aggregated and indexed for fast query performance.
   - Supports complex reporting and dashboarding.

3. **Supports Decision-Making**:
   - Enables predictive analytics, trend analysis, and performance monitoring.

---

## Data Warehouse Architecture

### **Components**
1. **Source Systems**:
   - Transactional systems (OLTP), flat files, APIs, or external feeds.

2. **ETL Processes**:
   - **Extract**: Retrieve data from source systems.
   - **Transform**: Cleanse and standardize data.
   - **Load**: Store data in the warehouse.

3. **Data Storage**:
   - Centralized storage for cleaned and transformed data.
   - Includes **staging**, **ODS (Operational Data Store)**, and the **warehouse**.

4. **Presentation Layer**:
   - Tools like Tableau, Power BI, or Looker for data visualization and reporting.

5. **Metadata and Governance**:
   - Stores data definitions, lineage, and rules for ensuring data quality.

---

## Data Modeling in Data Warehouses

Data modeling defines how data is organized, stored, and accessed in the warehouse. It involves designing **schemas** that dictate the structure and relationships between data entities.

### **1. Star Schema**

- **Definition**: A denormalized schema where a central fact table is surrounded by dimension tables.
- **Structure**:
  - **Fact Table**: Stores measurable business metrics (e.g., sales, revenue).
  - **Dimension Tables**: Contain descriptive attributes (e.g., product, customer, region).
- **Advantages**:
  - Simple and easy to query.
  - Optimized for read operations.
- **Use Case**:
  - Suitable for OLAP systems and business intelligence tools.

#### Example:
---

### **3. Galaxy Schema (Fact Constellation)**

- **Definition**: A schema with multiple fact tables sharing common dimension tables.
- **Structure**:
  - Fact tables are interlinked through shared dimensions.
- **Advantages**:
  - Supports complex analytical requirements.
- **Disadvantages**:
  - High complexity in design and querying.
- **Use Case**:
  - Suitable for enterprise data warehouses with multiple business areas.

---

## Dimensions in Data Warehousing

### **1. What are Dimensions?**
Dimensions provide descriptive context to the metrics in fact tables. They answer questions like "Who?", "What?", "Where?", and "When?"

#### **Examples**:
- **Customer Dimension**: Contains customer details (name, age, location).
- **Product Dimension**: Includes product attributes (category, brand, price).
- **Time Dimension**: Tracks dates, months, years.

---

### **2. Slowly Changing Dimensions (SCD)**

Slowly Changing Dimensions manage changes in dimensional data over time. They handle scenarios where attribute values in a dimension can change.

#### **Types of SCDs**:
1. **Type 0**: No changes are tracked; original data remains unchanged.
2. **Type 1**: Overwrites old values with new values (no history).
   - Use Case: Correcting errors.
3. **Type 2**: Tracks historical data by creating a new row for each change.
   - Use Case: Tracking customer address changes.
4. **Type 3**: Tracks limited history by adding a new column for each change.
   - Use Case: Storing "current" and "previous" attributes.

#### Example (Type 2):
| Customer_ID | Name    | Address      | Start_Date | End_Date  |
|-------------|---------|--------------|------------|-----------|
| 101         | John Doe| NYC          | 2020-01-01 | 2021-01-01|
| 101         | John Doe| LA           | 2021-01-02 | NULL      |

---

## Fact Tables

### **1. What are Fact Tables?**
Fact tables store quantitative data (measurable metrics) and contain foreign keys linking to dimension tables.

#### **Types of Facts**:
1. **Additive Facts**:
   - Can be summed across all dimensions (e.g., sales, revenue).
2. **Semi-Additive Facts**:
   - Can be summed across some dimensions but not others (e.g., account balances over time).
3. **Non-Additive Facts**:
   - Cannot be summed (e.g., percentages, ratios).

---

### **2. Factless Fact Tables**

- **Definition**: Fact tables that do not have measurable data but represent the occurrence of an event.
- **Example**:
  - Tracking student attendance:
    - Fact Table: `Attendance` (student_id, class_id, date_id).
- **Use Case**:
  - Useful for many-to-many relationships.

---

## Normalization and Denormalization

### **Normalization**
- **Definition**: Organizing data to reduce redundancy by splitting data into multiple related tables.
- **Use Case**:
  - Ensures data consistency in transactional systems (OLTP).
- **Disadvantages**:
  - Complex joins in querying.

### **Denormalization**
- **Definition**: Combining tables to optimize read performance at the cost of some redundancy.
- **Use Case**:
  - Ideal for analytical systems (OLAP).

---

## Performance Optimization Techniques

1. **Indexing**:
   - Speeds up query performance by indexing key columns.
2. **Partitioning**:
   - Divides large tables into smaller, manageable pieces.
3. **Materialized Views**:
   - Stores precomputed results for faster querying.

---

## Best Practices in Data Warehousing

1. **Understand Business Needs**:
   - Align schema design with reporting and analytical requirements.
2. **Implement Data Governance**:
   - Define clear ownership and data quality standards.
3. **Optimize ETL Pipelines**:
   - Ensure efficient and scalable data loading processes.

---

## Conclusion

Data warehousing provides the foundation for analytical systems, enabling organizations to make data-driven decisions. By understanding key concepts like dimensions, fact tables, schemas, and normalization, you can design efficient and scalable data warehouses that cater to diverse business needs.

---

### **Next Steps**
Explore the next chapter: [Data Lakes and Lakehouse Architectures](data-lakes-and-lakehouses)