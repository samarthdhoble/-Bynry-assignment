# StockFlow – Inventory Management System (Backend Engineering Case Study)

This repository contains my submission for the **Backend Engineering Internship Case Study** at **Bynry Inc.**.  
The project is structured into **three parts**, each implemented in a separate Google Colab notebook.  
For the final consolidated submission, see the [PDF](./StockFlow_Backend_CaseStudy_WithColoredLinks.pdf).

---

## 📂 Repository Structure
- **[Part 1: Code Review & Debugging](https://github.com/samarthdhoble/-Bynry-assignment/blob/main/PART1_assigenment.ipynb)**  
  - Reviewed and debugged a REST API endpoint for adding new products.  
  - Fixed issues related to request handling, validation, and response structure.

- **[Part 2: Database Design](https://github.com/samarthdhoble/-Bynry-assignment/blob/main/PART_2.ipynb)**  
  - Designed a relational database schema to handle companies, warehouses, products, suppliers, and bundles.  
  - Implemented relationships, constraints, and indexing strategies.  
  - Identified missing requirements and raised clarifying questions.  

  📊 **Entity Relationship Diagram (ERD):**  
  ![Database ERD](https://github.com/samarthdhoble/-Bynry-assignment/blob/main/DB%20-%20Entity%20Relationship%20Diagram.png)

- **[Part 3: API Design & Implementation](https://github.com/samarthdhoble/-Bynry-assignment/blob/main/PART_3.ipynb)**  
  - Implemented an API endpoint for low-stock alerts.  
  - Applied business rules: thresholds per product type, recent sales, multi-warehouse handling, supplier info.  
  - Considered scalability and handled edge cases.

---

## 🛠️ Tech & Tools
- **Python (Flask)** – API development  
- **SQL (PostgreSQL)** – Database schema design  
- **Google Colab** – Development & demonstration  
- **GitHub** – Version control & submission  

---

## 🚀 How to Use
1. Open the respective **Colab notebooks** linked above.  
2. Run the code blocks step by step to see the solutions.  
3. Review schema diagrams, SQL DDL, and API logic.  

---

## 📌 Assumptions
Since the problem statement was intentionally incomplete, the following assumptions were made:
- “Recent sales” = sales within the last **30 days**.  
- Default threshold = **10** if no product-type threshold is defined.  
- Prices are stored as **NUMERIC(12,4)** for precision.  
- `days_until_stockout = current_stock ÷ avg_daily_sales`.  
- Suppliers can serve **multiple companies**.  
- Bundles are defined at the **company level**; nested bundles not supported unless clarified.  

---

## ✨ Author
👤 **Samarth Dhoble**  
Backend Engineering Case Study Submission – **Bynry Inc.**  

⚡ Note: I used **AI (ChatGPT)** as an assistant to brainstorm, review, and refine code and documentation, while ensuring all solutions were customized, validated, and presented by me.
