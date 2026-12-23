markdown# Day 1 - Deploy to S3 using GitHub OIDC (No Access Keys)

## Problem Statement
Deploy a static website to AWS S3 using GitHub Actions, without using AWS Access Keys / Secret Keys. Use OIDC for secure authentication.

## Architecture
GitHub Actions -> OIDC Token -> IAM Role (AssumeRoleWithWebIdentity) -> S3 Bucket

## Steps

### 1. Create OIDC Provider in AWS
- Go to IAM > Identity Providers > Add Provider > OpenID Connect
- Provider URL: `https://token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`

### 2. Create IAM Role
- Go to IAM > Roles > Create Role > Web Identity
- Identity Provider: `token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`
- Permission: `AmazonS3FullAccess`
- Role Name: `github-oidc-s3-deploy-role`

### 3. GitHub Repository Setup
- Repository: `day1-oidc-s3-deploy`
- File: `index.html`
- File: `.github/workflows/deploy.yml`

### 4. GitHub Actions Workflow - deploy.yml
```yaml
name: Deploy to S3
on:
  push:
    branches: [ main ]
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::381940662662:role/github-oidc-s3-deploy-role
          aws-region: us-east-1
      - name: Deploy to S3
        run: aws s3 sync . s3://omee-demo-123-381940662662-us-east-1-an --exclude ".git/*" --exclude ".github/*"Real Debugging - The Most Important Part
Issue: Workflow stuck at "Assuming role with OIDC"
The workflow kept retrying Assuming role with OIDC and then failed with AccessDenied - Not authorized to perform sts:AssumeRoleWithWebIdentity.
Root Cause Found in CloudTrail
Checked CloudTrail > Event History > Event Name: AssumeRoleWithWebIdentity
User Name in CloudTrail was:javascriptrepo:omprakashjadhav87@97115491/day1-oidc-s3-deploy@1508046301:ref:refs/heads/mainGitHub's new OIDC sub format includes @AccountID after owner and repo name.
So the old Trust Policy repo:owner/repo:* did NOT match.
Final Fix - Trust Policyjson{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::381940662662:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:omprakashjadhav87*"
        }
      }
    }
  ]
}

Key Learning: Use repo:omprakashjadhav87_ with wildcard, not just repo:owner/repo.
Result
✅ index.html successfully deployed to S3
✅ Zero Access Keys - 100% Secure Deploy using OIDC

Interview Answer
"My OIDC AssumeRole was failing. I checked CloudTrail and found GitHub's sub format now includes @ID like repo:owner@id/repo@id:ref. So I fixed the Trust Policy using a wildcard repo:owner_ and the deployment succeeded."Author: Omprakash Jadhav | Day 1 - DevOps Hands-on Projectjavascript

**Push:**
git add LEARN.md
git commit -m "Add LEARN.md in English"
git push origin main