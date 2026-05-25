# Snip — Serverless URL Shortener

A production-grade URL shortener built entirely on AWS serverless infrastructure.

🔗 **Live Demo**: https://url-shortener-blue-delta.vercel.app

## Architecture
## Features

- 🔗 Shorten any URL instantly
- 📊 Real-time click analytics dashboard
- 🔁 Duplicate URL detection (same URL → same short code)
- ⚡ ~50ms response time via Lambda cold start optimization
- 🌍 Deployed in ap-south-1 (Mumbai) region

## Tech Stack

| Layer | Technology |
|---|---|
| Compute | AWS Lambda (Python 3.12) |
| Database | AWS DynamoDB (on-demand) |
| API | AWS API Gateway (HTTP API) |
| Frontend | Vanilla JS + HTML/CSS |
| Hosting | Vercel |

## AWS Services Used

- **Lambda** — 3 functions: shorten, redirect, stats
- **DynamoDB** — NoSQL table with `short_code` as partition key
- **API Gateway** — HTTP API with 3 routes
- **IAM** — least-privilege role for Lambda → DynamoDB access
- **CloudWatch** — automatic Lambda logging

## API Endpoints

| Method | Route | Description |
|---|---|---|
| POST | `/shorten` | Create a short URL |
| GET | `/{code}` | Redirect to original URL + track click |
| GET | `/stats` | Get all links with click counts |

## Local Setup

```bash
# Prerequisites: AWS CLI configured, Python 3.12
git clone https://github.com/TechnoDream956/url-shortener.git
cd url-shortener

# Deploy Lambda functions
cd lambda
zip shorten.zip shorten.py && zip redirect.zip redirect.py && zip stats.zip stats.py

# Update functions
aws lambda update-function-code --function-name url-shortener-create --zip-file fileb://shorten.zip --region ap-south-1
aws lambda update-function-code --function-name url-shortener-redirect --zip-file fileb://redirect.zip --region ap-south-1
aws lambda update-function-code --function-name url-shortener-stats --zip-file fileb://stats.zip --region ap-south-1
```

## Project Structure
## Author

**Arpit Sehrawat** — [@TechnoDream956](https://github.com/TechnoDream956)  
Bennett University | Cloud & Backend Developer
