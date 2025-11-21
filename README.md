# ML-based Intrusion Detection System (IDS) on AWS

> **Project**: Machine Learning-based Intrusion Detection System (IDS) implemented in Python and deployed on AWS.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [Architecture Diagram (High-level)](#architecture-diagram-high-level)
4. [Components & Technologies](#components--technologies)
5. [Prerequisites](#prerequisites)
6. [Setup & Installation (Local)](#setup--installation-local)
7. [AWS Setup & Deployment](#aws-setup--deployment)
8. [Data Collection & Preprocessing](#data-collection--preprocessing)
9. [Model Training & Evaluation](#model-training--evaluation)
10. [Serving / Inference](#serving--inference)
11. [Monitoring & Logging](#monitoring--logging)
12. [Security Considerations](#security-considerations)
13. [Cost Considerations](#cost-considerations)
14. [Troubleshooting](#troubleshooting)
15. [Contributing](#contributing)
16. [License & Contact](#license--contact)

---

## Project Overview

This repository contains a production-ready pattern for building an Intrusion Detection System (IDS) using machine learning. It demonstrates a full pipeline:

* ingest network/security logs,
* preprocess and feature-engineer traffic flows,
* train and evaluate ML models (classification / anomaly detection) in Python,
* deploy the model on AWS for real-time or batch inference,
* add monitoring, alerting and secure access.

Use cases: detection of port scans, DDoS, brute force attempts, suspicious lateral movement, and unknown anomalies.

---

## Key Features

* Support for both supervised (classification) and unsupervised (anomaly detection) models
* Automated preprocessing (scaling, categorical encoding, windowing/flow aggregation)
* Training orchestration (local & AWS SageMaker examples)
* Real-time inference via AWS Lambda + API Gateway or via a container on ECS/EKS
* Batch scoring using AWS Batch / AWS Lambda + S3
* Metrics, logs and drift detection using CloudWatch

---

## Architecture Diagram (High-level)

```
[Data Sources] --> (Kinesis / S3) --> [Preprocessing (Lambda / Glue)] --> [Feature Store / S3] --> [Model Training (SageMaker or local)] --> [Model Artifact in S3] --> [Endpoint (SageMaker / Lambda + ECR)] --> [Alerting (SNS / CloudWatch / PagerDuty)]
```

---

## Components & Technologies

* Language: Python 3.9+
* Libraries: pandas, numpy, scikit-learn, xgboost, joblib, boto3
* AWS Services: S3, SageMaker (optional), Lambda, API Gateway, Kinesis Data Streams / Firehose, IAM, CloudWatch, SNS, ECR, ECS/EKS (optional)
* Optional infra-as-code: AWS CloudFormation / Terraform

---

## Prerequisites

* AWS account with programmatic access and an IAM user or role with permissions for S3, SageMaker, Lambda, CloudWatch, and (if used) ECR/ECS.
* Python 3.9+ installed locally
* AWS CLI configured (`aws configure`)
* (Optional) Docker for building container images

---

## Setup & Installation (Local)

1. Clone repository

```bash
git clone <repo-url>
cd ml-aws-ids
```

2. Create Python virtual environment and install dependencies

```bash
python -m venv .venv
source .venv/bin/activate   # Linux / macOS
.venv\Scripts\activate     # Windows
pip install -r requirements.txt
```

3. Configure AWS CLI

```bash
aws configure
# set AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, region
```

4. Example commands

```bash
# run preprocessing
python src/preprocess.py --input data/raw/flows.csv --output data/processed/flows.parquet

# train locally
python src/train.py --data data/processed/flows.parquet --model-output models/ids_model.joblib

# run a local inference sample
python src/infer_local.py --model models/ids_model.joblib --sample data/sample_flow.json
```

---

## AWS Setup & Deployment

Below are sample deployment options.

### Option A — SageMaker Training + SageMaker Endpoint

1. Upload dataset to S3: `s3://<bucket>/datasets/ids/`
2. Use SageMaker training job (or `sagemaker` Python SDK) to train and push model artifact to S3.
3. Create SageMaker real-time endpoint for inference or use batch transform for batch scoring.

**Pros**: Managed training and scaling.
**Cons**: Higher cost if constantly running endpoints.

### Option B — Lambda for Real-time Scoring

1. Package inference code and saved model into a zip or container image.
2. Deploy to Lambda (or Lambda container from ECR) with sufficient memory.
3. Add API Gateway for external calls or Kinesis trigger for streaming events.

**Pros**: Very low latency for low throughput, pay-per-use.
**Cons**: /tmp storage and memory limits, cold start.

### Infrastructure Snippets

* Upload model to S3:

```bash
aws s3 cp models/ids_model.joblib s3://<bucket>/models/ids_model.joblib
```

* Create Lambda (zip method):

```bash
zip -r function.zip handler.py requirements.txt models/ids_model.joblib
aws lambda create-function --function-name ids-infer \
  --runtime python3.9 --handler handler.lambda_handler --zip-file fileb://function.zip \
  --role arn:aws:iam::123456789012:role/lambda-exec-role
```

---

## Data Collection & Preprocessing

* Supported input types: PCAP-derived flows, NetFlow/IPFIX, Suricata/Eve logs, system logs, CloudTrail, VPC flow logs
* Common preprocessing steps:

  * Flow aggregation (5s / 60s windows)
  * Feature extraction (byte counts, packet counts, duration, flags, entropy)
  * Categorical encoding (protocols, ports)
  * Scaling/normalization (RobustScaler / StandardScaler)
  * Handling class imbalance: upsampling, SMOTE, class weights

Files:

* `src/preprocess.py` — read raw logs -> produce feature table (Parquet/CSV)
* `notebooks/feature_exploration.ipynb` — EDA

---

## Model Training & Evaluation

* Example models provided:

  * Supervised: RandomForest, XGBoost, LogisticRegression
  * Unsupervised: IsolationForest, OneClassSVM, Autoencoders (PyTorch/Keras)

Training example (local):

```bash
python src/train.py --data data/processed/flows.parquet --model-output models/ids_model.joblib --model xgboost
```

Evaluation metrics:

* Classification: precision, recall, F1-score, ROC-AUC
* Anomaly detection: precision@k, ROC-AUC (if labels available), false positive rate

Save model with `joblib` or `pickle` and upload artifact to S3.

---

## Serving / Inference

### Lambda handler (simplified)

```python
# handler.py
import joblib, json
model = joblib.load('/opt/models/ids_model.joblib')

def lambda_handler(event, context):
    payload = json.loads(event['body'])
    features = payload['features']
    y_hat = model.predict([features])
    return {'statusCode':200,'body':json.dumps({'prediction': int(y_hat[0])})}
```

Mount model into `/opt` via Lambda layers for better packaging.

### SageMaker endpoint (inference script)

* Provide `inference.py` with `model_fn`, `input_fn`, `predict_fn`, `output_fn` compatible with SageMaker.

---

## Monitoring & Logging

* Send logs & metrics to CloudWatch
* Use CloudWatch Alarms for detection rate spikes or elevated false positives
* Store scored outputs in S3 / DynamoDB for auditing
* Optional: integrate with SIEMs (Splunk, ElasticSearch)

---

## Security Considerations

* Use least privilege IAM roles for Lambda / SageMaker.
* Encrypt data at rest (S3 SSE) and in transit (HTTPS endpoints).
* Rotate credentials and use AWS Secrets Manager for sensitive configs.
* Sanitize and validate incoming payloads to inference endpoints to prevent injection attacks.

---

## Cost Considerations

* SageMaker endpoints incur continuous costs. Use multi-model endpoints, autoscaling, or serverless endpoints to save cost.
* Lambda is cost-effective for sporadic traffic but might not fit high-throughput needs.
* Use S3 lifecycle rules for old artifacts.

---

## Troubleshooting

* `Model not found` on Lambda: ensure model is included or use Layer/ECR.
* High false positives: tune thresholds, retrain with updated labeled data, or use ensemble methods.
* Cold starts: provisioned concurrency (Lambda) or keep small SageMaker instance warm.

---

## Contributing

Contributions welcome.

* Fork the repo
* Create a feature branch
* Submit PR with tests and documentation

---

## License & Contact

* License: MIT (change as needed)
* Maintainer: *Your Name* — `you@example.com`

---

### Useful Commands & References

* AWS CLI: [https://docs.aws.amazon.com/cli/latest/](https://docs.aws.amazon.com/cli/latest/)
* Boto3: [https://boto3.amazonaws.com/](https://boto3.amazonaws.com/)
* SageMaker examples: [https://github.com/aws/amazon-sagemaker-examples](https://github.com/aws/amazon-sagemaker-examples)

