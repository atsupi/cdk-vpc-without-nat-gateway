# cdk-vpc-without-nat-gateway

[![CI](https://github.com/atsupi/cdk-vpc-without-nat-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/atsupi/cdk-vpc-without-nat-gateway/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)
![AWS CDK](https://img.shields.io/badge/AWS-CDK-FF9900?logo=amazonaws&logoColor=white)

検証・学習環境のランニングコストを最小化するため、NAT Gateway を配置せず Public Subnet と Internet Gateway のみで構築する AWS CDK（TypeScript）インフラテンプレートです。

## Architecture

```mermaid
flowchart LR
    IGW[Internet Gateway] <--> PublicSubnet[Public Subnets x 2 AZ]
    PublicSubnet --- Note[NAT Gateways: 0 / Cost-Optimized]
```

## Tech Stack

- **​IaC / Language:** AWS CDK v2, TypeScript (Strict Mode)
​- **AWS Resources:** Amazon VPC, Public Subnets, Internet Gateway
​- **Testing & CI:** Vitest / CDK Assertions, GitHub Actions

## ​Getting Started

```bash
# 依存パッケージのインストール
npm install

# CloudFormation テンプレートの合成検証
npx cdk synth

# 型チェック & スタックテストの実行
npx tsc --noEmit && npx vitest run
```
