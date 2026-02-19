# Fish Market ETL Pipeline

This project is a hands-on exercise designed to practice building a functional **ETL (Extract, Transform, Load)** pipeline. It demonstrates how to automate the flow of data between cloud storage (AWS S3), local development environments (Google Colab), and persistent storage (Google Drive).

## 🚀 Project Overview
The pipeline automates the retrieval of fish market sales data, performs statistical transformations to calculate species-specific averages, and uploads the refined results back to a production-ready S3 bucket.

### 🏗️ Pipeline Architecture

1.  **Extract**: 
    * Connects to **AWS S3** using the `boto3` library.
    * Navigates specific S3 prefixes (folders) to locate daily CSV files.
    * Downloads raw data (`fish-market.csv`, `fish-market-mon.csv`, `fish-market-tues.csv`) from the `data-eng-resources` bucket.

2.  **Transform**: 
    * Mounts **Google Drive** to access or store persistent project files.
    * Utilizes **Pandas** to load raw CSV data.
    * Aggregates the dataset by `Species`.
    * Computes the **average** for key physical metrics: `Weight`, `Length1`, `Length2`, `Length3`, `Height`, and `Width`.

3.  **Load**:
    * Generates new CSV files with the prefix `transformed_`.
    * Uploads the processed datasets back to a centralized AWS S3 folder: `se-data-folder/fish/jorgem/`.

## 🛠️ Key Technical Skills Applied

* **Cloud Infrastructure**: Managed AWS IAM credentials and interacted with S3 object storage via Python.
* **Data Engineering**: Built a bridge between cloud storage (S3) and cloud-based notebooks (Colab/Drive).
* **Defensive Programming**: Implemented robust **error handling** for common failures like `404 Not Found` (S3 Key errors), case-sensitive pathing, and file existence checks.
* **Modular Development**: Organized logic into separate scripts for transformation and ingestion to ensure the code is maintainable and scalable.

## 🗂️ Technologies Used
* **Language**: Python 3
* **Libraries**: `boto3`, `pandas`, `os`, `google.colab`
* **Cloud**: AWS (S3)
* **Storage**: Google Drive

---
*This project was completed as part of a Data Engineering hands-on training module.*
