# 📑 Invoice Data Extraction Project (OCR & Automation)

## 📋 Project Overview
This project focuses on automating the extraction of financial data from a large batch of invoices (100+ images). By leveraging **Optical Character Recognition (OCR)**, the system transforms unstructured image data into a professional, structured Excel report.

---

## 🛠️ Technical Implementation
*   **OCR Engine:** `EasyOCR` – used for high-accuracy text detection in multiple languages.
*   **Data Processing:** `Pandas` – employed for data structuring and cleaning.
*   **Pattern Matching:** `Regex` – used to precisely extract currency values and tax identifiers.
*   **Export Engine:** `XlsxWriter` – utilized to create a highly formatted and professional Excel output.

---

## ⚙️ Key Features
1.  **Batch Processing:** Automatically loops through all images in the input directory.
2.  **Robust Extraction:** Captures critical data:
    *   `Invoice Details`: Number and Issue Date.
    *   `Entity Info`: Seller/Client names, addresses, and Tax IDs.
    *   `Financials`: Net Worth, VAT, and Gross Worth.
3.  **Stability:** Configured to run on **CPU** to ensure compatibility across all environments, avoiding CUDA/GPU errors.
4.  **Premium Formatting:** 
    *   Automatic column width adjustment.
    *   Styled headers (Midnight Blue theme).
    *   Full table borders for enhanced readability.

---

## 📂 Final Output
The system generates a file named `Elegant_Invoices_Report.xlsx`, which is a ready-to-use business report containing all extracted data mapped to their respective source file names.
---
**Done by: [Yehia]**
| Before Cleaning (Missing Values) | After Cleaning (Structured Data) |
| :---: | :---: |
| ![Before](Before.png) | ![After](After.png) |
