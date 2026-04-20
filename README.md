# SAP SD – Order-to-Cash (O2C) – Complete Sales Cycle
## KIIT Capstone Project | 2026

**Student:** Aneesh Kumar Yadav  
**Roll No:** 23052301  
**Batch/Program:** B.Tech CSE  
**Module:** SAP Sales & Distribution (SD)  
**Submission Date:** April 21, 2026  

---

## Project Overview

This capstone project demonstrates the end-to-end Order-to-Cash (O2C) business process
implemented in SAP SD for fictitious company **AKY Enterprises Pvt. Ltd.**

The O2C cycle covers 8 sequential steps — from Customer Inquiry to Accounts Receivable
Clearing — using standard SAP transaction codes with cross-module integration (SD + MM + FI).

---

## Contents of This ZIP

| File | Description |
|------|-------------|
| `SAP_O2C_Project_Aneesh_Kumar_Yadav.pdf` | Full project documentation (6 pages, A4) |
| `screenshots/Step1_Inquiry_VA11.png` | SAP screen – Create Inquiry (VA11) |
| `screenshots/Step2_Quotation_VA21.png` | SAP screen – Create Quotation (VA21) |
| `screenshots/Step3_SalesOrder_VA01.png` | SAP screen – Create Sales Order (VA01) |
| `screenshots/Step4_OutboundDelivery_VL01N.png` | SAP screen – Outbound Delivery (VL01N) |
| `screenshots/Step5_PGI_VL02N.png` | SAP screen – Picking & Post Goods Issue (VL02N) |
| `screenshots/Step6_Billing_VF01.png` | SAP screen – Billing / Invoice (VF01) |
| `screenshots/Step7_Payment_F28.png` | SAP screen – Incoming Payment (F-28) |
| `screenshots/Step8_ARClearing_F32.png` | SAP screen – AR Clearing (F-32) |
| `README.md` | This file |

---

## 8-Step O2C Process Summary

| Step | Activity | T-Code | Output Document |
|------|----------|--------|-----------------|
| 1 | Customer Inquiry | VA11 | Inquiry No. 1000001 |
| 2 | Create Quotation | VA21 | Quotation No. 2000001 |
| 3 | Sales Order Creation | VA01 | Sales Order No. 3000001 |
| 4 | Outbound Delivery | VL01N | Delivery No. 8000001 |
| 5 | Picking & Post Goods Issue | VL02N | Stock reduced + COGS posted |
| 6 | Billing / Invoice | VF01 | Invoice No. 9000001 |
| 7 | Incoming Payment | F-28 | Payment Doc No. 1500001 |
| 8 | AR Clearing | F-32 | Clearing Doc No. 1600001 |

---

## Tech Stack

- SAP ERP (ECC 6.0 / S/4HANA)
- SAP SD (Sales & Distribution) – Primary Module
- SAP MM (Materials Management) – Inventory Integration
- SAP FI (Financial Accounting) – Finance Integration
- SAP GUI / SAP Fiori
- ABAP (for custom ALV reports)

---

*Institute: KIIT – Kalinga Institute of Industrial Technology*
