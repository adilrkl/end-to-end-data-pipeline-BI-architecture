# End-to-End Data Pipeline & BI Architecture

## English Version

This repository documents an end-to-end data pipeline and Business Intelligence (BI) architecture project that simulates real-world scenarios. The primary goal of the project is to demonstrate a robust and automated workflow for automatic data ingestion from various sources, transformation, and presentation in a modern BI dashboard.

## 🏛️ Project Architecture

The following diagram visualizes the complete data flow from source to final reporting.

![Architecture Diagram](End-to-End%20Data%20Pipeline%20&%20BI%20Architecture.png)

## 🛠️ Technology Stack

-   **Containerization:** Docker
-   **Data Sources:**
    -   FTP Server (running on Docker) - For structured `.csv` files.
    -   Microsoft SQL Server Express - To simulate customer's operational database.
-   **ETL (Extract, Transform, Load):**
    -   Microsoft SQL Server Integration Services (SSIS)
-   **Central Database (Data Warehouse/Staging):**
    -   Microsoft SQL Server Developer Edition
-   **Automation:**
    -   SQL Server Agent
-   **Business Intelligence & Reporting:**
    -   Microsoft Power BI Desktop
    -   Microsoft Power BI Service
    -   Power BI Gateway (for on-premise data refresh)

## 📋 Workflow

This architecture divides the data journey into 5 main steps:

### 1. Data Generation & Ingestion

The project simulates two different data sources:
-   **FTP Server:** A Docker-based FTP server where customers periodically upload data files in `.csv` format.
-   **Operational Database (SQL Server Express):** A primary database that holds real-time data fed by customer's own applications.

### 2. ETL Process (Data Extraction and Transformation with SSIS)

-   An **SSIS package** developed in Visual Studio connects to these two different data sources (FTP and SQL Server Express).
-   It checks these sources at specified intervals and extracts new or modified data (`Extract`).
-   Applies necessary data cleaning, merging, or transformation steps (`Transform`).
-   Finally, loads the processed and cleaned data into the central **SQL Server Developer** database (`Load`).

### 3. Process Automation (with SQL Server Agent)

-   The created SSIS package is deployed to the central **SQL Server Developer** server.
-   A **Job** is created on **SQL Server Agent** to automatically run this SSIS package according to a specific schedule (e.g., every night at 3:00 AM).
-   Through this automation, the entire ETL process runs regularly without manual intervention.

### 4. Data Visualization (Power BI)

-   Using **Power BI Desktop**, a connection is established to the central **SQL Server Developer** database.
-   Interactive reports and data visualizations (tables, charts, etc.) are created using the cleaned data in this database.
-   After the report design is completed, it is published on the cloud-based **Power BI Service**.

### 5. Automatic Data Refresh (Power BI Gateway)

-   It's critical that published reports always show the most current data.
-   **Power BI Gateway** establishes a secure bridge between Power BI Service in the cloud and the on-premise SQL Server database.
-   Through the Gateway, scheduled data refresh is configured on Power BI Service. This ensures reports are automatically updated at specified intervals (e.g., 4 times per day).

## 🎯 Project Objectives and Achievements

This project is designed to demonstrate the following competencies:
-   Integrating different data sources.
-   Designing complex ETL workflows using SSIS.
-   Automating processes with SQL Server Agent.
-   Data modeling and creating effective reports with Power BI.
-   Managing data refresh processes with Gateway to establish an end-to-end sustainable BI solution.

---

## Türkçe Versiyon / Turkish Version

Bu repository, gerçek dünya senaryosunu simüle eden, uçtan uca bir veri boru hattı ve İş Zekası (BI) mimarisi projesini belgelemektedir. Projenin temel amacı, farklı kaynaklardan gelen verilerin otomatik olarak alınması (ingestion), dönüştürülmesi (transformation) ve modern bir BI panosunda sunulması için sağlam ve otomatikleştirilmiş bir iş akışı göstermektir.

## 🏛️ Proje Mimarisi

Aşağıdaki şema, verinin kaynaktan nihai rapora kadar olan tüm akışını görselleştirmektedir.

![Architecture Diagram](End-to-End%20Data%20Pipeline%20&%20BI%20Architecture.png)

## 🛠️ Teknoloji Yığını (Technology Stack)

-   **Containerization:** Docker
-   **Veri Kaynakları (Data Sources):**
    -   FTP Sunucusu (Docker üzerinde çalışan) - Yapılandırılmış `.csv` dosyaları için.
    -   Microsoft SQL Server Express - Müşterinin operasyonel veritabanını simüle etmek için.
-   **ETL (Extract, Transform, Load):**
    -   Microsoft SQL Server Integration Services (SSIS)
-   **Merkezi Veritabanı (Data Warehouse/Staging):**
    -   Microsoft SQL Server Developer Edition
-   **Otomasyon (Automation):**
    -   SQL Server Agent
-   **İş Zekası ve Raporlama (BI & Reporting):**
    -   Microsoft Power BI Desktop
    -   Microsoft Power BI Service
    -   Power BI Gateway (On-premise data refresh için)

## 📋 İş Akışı (Workflow)

Bu mimari, verinin yolculuğunu 5 ana adıma ayırır:

### 1. Veri Üretimi ve Toplama (Data Generation & Ingestion)

Proje, iki farklı veri kaynağını simüle eder:
-   **FTP Sunucusu:** Müşterilerin periyodik olarak `.csv` formatında veri dosyaları bıraktığı, Docker üzerinde çalışan bir FTP sunucusu.
-   **Operasyonel Veritabanı (SQL Server Express):** Müşterinin kendi uygulamaları tarafından beslenen ve anlık verileri tutan birincil veritabanı.

### 2. ETL Süreci (SSIS ile Veri Çıkarma ve Dönüştürme)

-   Visual Studio'da geliştirilen bir **SSIS paketi**, bu iki farklı veri kaynağına (FTP ve SQL Server Express) bağlanır.
-   Belirlenen zaman aralıklarında bu kaynakları kontrol eder. Yeni veya değiştirilmiş verileri ayıklar (`Extract`).
-   Gerekli veri temizleme, birleştirme veya dönüştürme adımlarını uygular (`Transform`).
-   Son olarak, işlenmiş ve temizlenmiş veriyi merkezi **SQL Server Developer** veritabanına yükler (`Load`).

### 3. Sürecin Otomasyonu (SQL Server Agent ile)

-   Oluşturulan SSIS paketi, merkezi **SQL Server Developer** sunucusuna dağıtılır (deploy edilir).
-   **SQL Server Agent** üzerinde, bu SSIS paketini belirli bir takvime göre (örneğin, her gece saat 03:00'te) otomatik olarak çalıştıracak bir **Job** (görev) oluşturulur.
-   Bu otomasyon sayesinde tüm ETL süreci, manuel müdahaleye gerek kalmadan düzenli olarak çalışır.

### 4. Veri Görselleştirme (Power BI)

-   **Power BI Desktop** kullanılarak, merkezi **SQL Server Developer** veritabanına bağlantı kurulur.
-   Bu veritabanındaki temizlenmiş veriler kullanılarak interaktif raporlar ve veri görselleştirmeleri (tablolar, grafikler vb.) oluşturulur.
-   Raporun tasarımı tamamlandıktan sonra bulut tabanlı **Power BI Service** üzerinde yayımlanır.

### 5. Otomatik Veri Yenileme (Power BI Gateway)

-   Yayımlanan raporların her zaman en güncel veriyi göstermesi kritik öneme sahiptir.
-   **Power BI Gateway**, buluttaki Power BI Service ile yerel ağdaki (on-premise) SQL Server veritabanı arasında güvenli bir köprü kurar.
-   Gateway sayesinde Power BI Service üzerinde zamanlanmış veri yenileme (scheduled refresh) ayarlanır. Bu, raporların belirlenen aralıklarla (örneğin, günde 4 kez) otomatik olarak güncellenmesini sağlar.

## 🎯 Projenin Amaçları ve Kazanımlar

Bu proje, aşağıdaki yetkinlikleri göstermek amacıyla tasarlanmıştır:
-   Farklı veri kaynaklarını entegre etme.
-   SSIS kullanarak karmaşık ETL iş akışları tasarlama.
-   SQL Server Agent ile süreçleri otomatize etme.
-   Veri modelleme ve Power BI ile etkili raporlar oluşturma.
-   Veri yenileme süreçlerini Gateway ile yöneterek uçtan uca sürdürülebilir bir BI çözümü kurma.