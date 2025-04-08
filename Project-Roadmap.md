### **Phase 0: CI/CD + Local Environment Setup**

**Goal**: Set up development and deployment workflows.

-   Create Conda environments yaml files (`cdk-dev`, `ml-dev`)
-   Scaffold GitHub Actions CI/CD pipeline for CDK
-   Set up CDK project in Python deploy S3 bucket and IAM permissions
-   Store AWS credentials in GitHub Secrets

**Deliverables**:

-   `.github/workflows/deploy.yml`
-   `cdk/` directory with base infra
-   GitHub Actions deploying infra stack automatically

**Tech stack**:

`AWS CDK (Python)`, `GitHub Actions`, `Conda`, `IAM`, `S3`

---

### **Phase 1: Local Model Training + Testing**

**Goal**: Fine-tune GPT-2 model locally and validate outputs.

**Steps**:

-   Train DistilGPT-2 on headlines dataset in Jupyter Notebook
-   Test model and tune hyperparameters
-   Run local predictions to validate quality
-   Save model and tokenizer to disk (`.save_pretrained`)

**Deliverables**:

-   Jupyter notebook with training + testing code
-   `upload_model.py` script to upload artifacts to S3
-   Exported artifacts in `models/`

**Tech stack**:

`Hugging Face Transformers`, `Jupyter`, `PyTorch`, `S3`, `Boto3`

---

### **Phase 2: Inference Deployment in AWS**

**Goal**: Deploy the trained model as a **SageMaker Serverless Inference Endpoint**.

**Steps**:

-   Use CDK to create:
    - `S3 bucket` for artifacts
    - `IAM role` for SageMaker
    - `CfnModel`, `CfnEndpointConfig`, and `CfnEndpoint`
-   Upload model.tar.gz to S3
-   Deploy endpoint via CDK
-   Invoke endpoint using `invoke_endpoints.py`

**Deliverables**:

-   `inference_stack.py` with SageMaker setup
-   Endpoint name stored in SSM
-   Successfully invoked endpoint with real output

**Tech stack**:

`SageMaker Serverless`, `CDK`, `SSM`, `Boto3`, `IAM`, `S3`

---

### **Phase 3: API Gateway + Lambda + Network Security + Unit Testing**

**Goal**: Expose inference endpoint via HTTP API and add pre-processing logic.

**Steps**:

-   Add `Lambda function` that:
    - Validates input
    - Sends request to SageMaker
    - Handles errors / warm-up logic
-   Add `API Gateway` endpoint (public or secured)
-   Start creating unit + integration tests for Lambda
-   Add rate limiting / throttling to prevent abuse

**Deliverables**:

-   `lambda_handler.py`
-   CDK deployment of API Gateway + Lambda
-   `tests/` directory with test cases

**Tech stack**:

`API Gateway`, `Lambda`, `Pytest`, `SSM`, `IAM`, `CloudWatch Logs`

---

### **Phase 4: Frontend UI + Route 53 + Hosting**

**Goal**: Build a basic user-facing UI connected to the API.

**Steps**:

-   Build static HTML + JS frontend (prompt input, response output)
-   Add upvote/downvote buttons (disabled initially)
-   Host frontend via S3 static website hosting
-   Connect domain using Route 53 and SSL via ACM

**Deliverables**:

-   `frontend/index.html`, `style.css`, `script.js`
-   Route 53 configuration
-   CDN (optional: CloudFront for HTTPS)

**Tech stack**:

`S3 static hosting`, `Route 53`, `HTML/JS`, `CloudFront (optional)`

---

### **Phase 5: Feedback System with Aurora**

**Goal**: Store responses + feedback using Aurora Serverless.

**Steps**:

-   Provision Aurora Serverless v2 with CDK
-   Add upvote/downvote recording in Lambda
-   Store: prompt, response, model, feedback, timestamp

**Deliverables**:

-   Aurora SQL schema + CDK definition
-   Updated Lambda logic to write to DB
-   UI integration: thumbs up/down + Ajax POST to API

**Tech stack**:

`Aurora Serverless`, `CDK`, `PostgreSQL or MySQL`, `Lambda`, `S3`

---

### **Phase 6: A/B Testing + CloudWatch Metrics + Model Labels**

**Goal**: Route requests between two models and visualize metrics.

**Steps**:

-   Deploy GPT-Lite variant alongside GPT-2
-   Use SageMaker Production Variants for A/B testing
-   Log model name in responses
-   Create dashboard for:
    - Feedback per model
    - Latency, error rate, traffic split

**Deliverables**:

-   CDK A/B config
-   CloudWatch metrics setup
-   Dashboard in CloudWatch or QuickSight

**Tech stack**:

`SageMaker production variants`, `CloudWatch`, `Aurora`, `QuickSight (optional)`

---

### **Phase 7: Classifier Integration (BERT or Similar)**

**Goal**: Auto-classify model output (e.g., category: sports, politics...).

**Steps**:

-   Train lightweight BERT classifier
-   Deploy it as second SageMaker endpoint
-   Extend Lambda to:
    - Route output to classifier
    - Store prediction in Aurora
    - Return category to frontend

**Deliverables**:

-   `bert_classifier/`
-   Updated Lambda + Aurora schema
-   Category displayed in UI

**Tech stack**:

`SageMaker`, `Transformers`, `Lambda`, `Aurora`, `JS UI update`

---

### **Phase 8: Model Versioning + Metadata Logging**

**Goal**: Keep track of model lineage and training config.

**Steps**:

- Use SageMaker Model Registry or structured version tagging
- Store:
    - Training date
    - Dataset hash
    - Epochs, loss, accuracy
- Extend dashboard to include version-level stats

**Deliverables**:

- CDK or notebook-based model version tracking
- Metadata in Aurora or tags
- Dashboard updated with version insights

**Tech stack**:

`SageMaker Model Registry`, `Aurora`, `CloudWatch`, `CDK`

---

### **Phase 9: Security + Alerts**

**Goal**: Harden APIs and monitor for anomalies.

**Steps**:

- Add token-based auth (JWT or IAM)
- Rate limiting + WAF for public API
- Add alerts (e.g., SNS or Slack) for:
    - High latency
    - Endpoint failure
    - Drift from baseline

**Deliverables**:

- Secured API Gateway config
- Alerting rules + SNS/Slack integration
- WAF ruleset

**Tech stack**:

`JWT`, `AWS WAF`, `SNS`, `Lambda`, `API Gateway`

---

### **Phase 10+: MLOps Enhancements**

**Future Ideas**:

- CI/CD for model training using SageMaker Pipelines or GitHub Actions
- Auto-retraining on new data
- Drift detection
- Cost optimization logic (e.g., shut down unused endpoints)