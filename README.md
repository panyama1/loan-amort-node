# Loan Amortization API

A serverless loan amortization calculator built with Node.js, deployed as
an AWS Lambda function behind an API Gateway HTTP API.

## Endpoint

POST /amortization

### Request body
{
  "principal": 200000,
  "annual_interest_rate": 0.06,
  "term_months": 360,
  "start_date": "2024-01-01",
  "extra_payment": 0,
  "include_schedule": true
}

### Response
{
  "monthly_payment": 1199.1,
  "total_interest": 231676.43,
  "total_paid": 431676.43,
  "schedule": [ ... ]
}

## Deploy
sam build
sam deploy --guided

## CI/CD
Pushes to `main` automatically build and deploy via GitHub Actions
(see .github/workflows/deploy.yml).
