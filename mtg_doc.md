# Mortgage Documents Integration Plan for SDE 

## Overview
This document outlines the current architecture of the SDE for deed documents and provides a detailed plan to integrate mortgage document processing using the existing Backend_MTG components.

## Current System Architecture

### Components Overview
- **Frontend**: Flask/FastAPI web application for user uploads and management
- **Backend**: 6 scalable FastAPI services for deed document processing
- **Infrastructure**: Nginx load balancer, RabbitMQ message queue, MySQL database
- **Processing**: OCR → BERT → LLM parsing pipeline

### Current Deed Document Flow

#### ZIP Upload Processing
```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant R as RabbitMQ
    participant B as Backend
    participant DB as MySQL

    U->>F: Upload ZIP with TIFFs
    F->>F: Unzip to user directory
    F->>DB: Log upload status
    U->>F: Click Extract
    F->>R: Publish to ZIP_QUEUE
    R->>B: Consume job
    B->>B: Process each TIFF (OCR→BERT→LLM)
    B->>R: Publish response to ZIP_RESPONSE_QUEUE
    R->>F: Consume response
    F->>DB: Update status & download link
    F->>U: Send email/Teams notification
```

#### Key Functions/Services (Deed Processing)
- **Frontend/routes_upload_extract.py**: Upload handling, RabbitMQ publishing
- **Backend/final_run.py**: Main pipeline, API endpoints
- **Backend/ocr_updated.py**: Azure OCR processing
- **Backend/classifyDocument.py**: Document type classification
- **Backend/postProcessingPipeline.py**: BERT and LLM parsing
- **Infrastructure**: Nginx routing, RabbitMQ queuing, MySQL storage

## Mortgage Documents Current State

### Backend_MTG Analysis
- **LLM_API.py**: OpenAI GPT parsing for borrower/lender names and addresses
- **LLM_main.py**: Script to process Excel files with extracted data
- **Missing Components**: OCR, BERT pipeline
- **Status**: currently handles post bert extraction, processing and LLM parsing


## Integration Plan

### Proposed Architecture
```mermaid
graph TB
    subgraph "User Interface"
        UI[Frontend Flask/FastAPI
Port 8000]
    end

    subgraph "Load Balancer"
        NG[Nginx
Port 8080]
    end

    subgraph "Deed Backend Services"
        B1[backend1
Port 8001]
        B2[backend2
Port 8002]
        B3[backend3
Port 8003]
        B4[backend4
Port 8004]
        B5[backend5
Port 8005]
        B6[backend6
Port 8006]
    end

    subgraph "Mortgage Backend Services"
        M1[backend_mtg1
Port 8011]
        M2[backend_mtg2
Port 8012]
        M3[backend_mtg3
Port 8013]
    end

    subgraph "Message Queues"
        RQ_DEED[RabbitMQ ZIP_QUEUE
Deed Processing]
        RQ_MTG[RabbitMQ MTG_ZIP_QUEUE
Mortgage Processing]
    end

    subgraph "Database"
        DB[MySQL
Port 3307]
    end

    UI --> NG
    NG --> B1
    NG --> B2
    NG --> B3
    NG --> B4
    NG --> B5
    NG --> B6
    NG --> M1
    NG --> M2
    NG --> M3

    UI --> RQ_DEED
    UI --> RQ_MTG

    RQ_DEED --> B1
    RQ_DEED --> B2
    RQ_DEED --> B3
    RQ_DEED --> B4
    RQ_DEED --> B5
    RQ_DEED --> B6

    RQ_MTG --> M1
    RQ_MTG --> M2
    RQ_MTG --> M3

    UI --> DB
    B1 --> DB
    B2 --> DB
    B3 --> DB
    B4 --> DB
    B5 --> DB
    B6 --> DB
    M1 --> DB
    M2 --> DB
    M3 --> DB
```

### Mortgage Processing Flow
```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant R as RabbitMQ
    participant M as Backend_MTG
    participant DB as MySQL

    U->>F: Upload ZIP with MTG TIFFs
    F->>F: Filter DocType = MTG
    F->>F: Unzip to user directory
    F->>DB: Log upload status
    U->>F: Click Extract
    F->>R: Publish to MTG_ZIP_QUEUE
    R->>M: Consume job
    M->>M: Process each MTG TIFF
    Note over M: OCR → BERT → LLM
    M->>R: Publish response to MTG_ZIP_RESPONSE_QUEUE
    R->>F: Consume response
    F->>DB: Update status & download link
    F->>U: Send email/Teams notification
```

## Implementation Steps

### Complete Backend_MTG Development
1. **Add OCR Component**
   - Copy/reuse `ocr_updated.py` from Backend/
   - Configure Azure OCR settings for mortgage documents



3. **Add BERT Component**
   - Create modularized post-processing functions

4. **Create Main Pipeline**
   - Create `mtg_final_run.py` (FastAPI app)
   - Implement `mtg_final_pipeline()` function
   - Add RabbitMQ consumer for MTG_ZIP_QUEUE
   - Add API endpoints: `/backend_services_mtg_folder`, `/ner/inference`

5. **Containerization**
   - Create `Dockerfile` for Backend_MTG
   - Create `requirements.txt`
   - Build image: `sde_azure_backend_mtg_rabbit`

### : Infrastructure Updates
1. **Docker Compose Updates**
   ```yaml
   backend_mtg1:
     image: sde_azure_backend_mtg_rabbit
     # ... similar config to backend1
     ports:
       - "8011:80"
   ```

2. **Nginx Configuration Updates**
   ```nginx
   upstream backend_mtg_cluster {
       least_conn;
       server backend_mtg1:8000 max_fails=3 fail_timeout=10s;
       server backend_mtg2:8000 max_fails=3 fail_timeout=10s;
       server backend_mtg3:8000 max_fails=3 fail_timeout=10s;
   }

   location ^~ /backend_services_mtg_zip {
       proxy_pass http://backend_mtg_cluster;
       # ... proxy settings
   }
   ```

3. **RabbitMQ Queue Setup**
   - Add `MTG_ZIP_QUEUE`
   - Add `MTG_ZIP_RESPONSE_QUEUE`

### 3: Frontend Integration
1. **Update Document Type Support**
   - Modify `ALLOWED_DOCTYPES = {"DEED", "MTG"}`
   - Update Excel processing to handle MTG documents

2. **Add Routing Logic**
   - Detect `DocType` in uploaded Excel
   - Route MTG documents to mortgage processing paths
   - Use separate RabbitMQ queues for MTG jobs

3. **Update Response Handling**
   - Modify `zip_response_listener()` for MTG responses
   - Ensure proper status updates and notifications

### 4: Testing and Deployment
1. **Unit Testing**
   - Test individual components (OCR, classification, NER, LLM)
   - Validate mortgage-specific field extraction

2. **Integration Testing**
   - End-to-end ZIP processing for mortgage documents
   - Load testing with multiple concurrent jobs
   - Error handling and recovery testing

3. **Production Deployment**
   - Deploy updated containers
   - Monitor performance and scaling
   - Update documentation

## Key Technical Considerations

### Performance and Scaling
- **Separate Clusters**: Independent scaling for deed vs mortgage processing
- **Queue Isolation**: Prevents job conflicts between document types
- **Load Balancing**: Nginx distributes load across mortgage backend instances

### Data Consistency
- **Standardized Output**: Maintain consistent Excel column naming
- **Database Schema**: Reuse existing tables with document type flags
- **Shared Resources**: Common MySQL, file storage, notification systems

### Risk Mitigation
1. **Backward Compatibility**: Ensure deed processing remains unaffected
2. **Gradual Rollout**: Test mortgage features before full deployment
3. **Monitoring**: Implement logging and alerting for mortgage processing

 
