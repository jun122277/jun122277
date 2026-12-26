### DevSecOps / Cloud Security / Platform SRE

![AWS SAP](https://img.shields.io/badge/Certified-AWS%20Solutions%20Architect%20Professional%20(SAP)-FF9900?logo=amazonwebservices&logoColor=white)
![CKS](https://img.shields.io/badge/Certified-Kubernetes%20Security%20Specialist%20(CKS%20%2F%20CKA)-326CE5?logo=kubernetes&logoColor=white)
![Go](https://img.shields.io/badge/Go-1.26+-00ADD8?logo=go&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-Zero--Destroy%20IaC-844FBA?logo=terraform&logoColor=white)
[![Zenn](https://img.shields.io/badge/Zenn-@jun1222-3EA8FF?logo=zenn&logoColor=white)](https://zenn.dev/jun1222)

侵入前提（**Assumed Breach**）のクラウド・コンテナセキュリティ設計、無停止（`0 to destroy`）IaC リファクタリング、および Go によるセキュリティ自動化・ゼロトラスト生成 AI（Amazon Bedrock）ガバナンスを専門領域としています。

---

### Flagship Project

#### 🛡️ [aegis-zero-trust-platform](https://github.com/jun122277/aegis-zero-trust-platform)
[![CI Security & Go Verification](https://github.com/jun122277/aegis-zero-trust-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/jun122277/aegis-zero-trust-platform/actions/workflows/ci.yml)

**Multi-Account AWS Security & GenAI Governance (SAP / DOP / AIP-C01) × Zero-Destroy Terraform × Hardened Kubernetes (Cilium eBPF/L7 & CEL) × Pure-Go Security Engines**

- **証跡を消さない無殺傷コンテナ封じ込め（CKS × Cilium eBPF/L7 × Go）**: 侵害 Pod を即 `delete` してメモリ・`/proc` 証跡を失うアンチパターンを排し、定数時間 HMAC / `kube-system` 誤隔離防止ガード通過後に `quarantine=isolated` & `traffic=drained` ラベルで `EndpointSlice` ドレイン＋Cilium eBPF 全通信遮断（**再起動 `0` 回・無停止フェイルオーバー**を毎 PR の kind + Cilium 1.16 実クラスタ CI で実証）。
- **マルチアカウント WORM 監査隔離と無停止 State 分割（AWS SAP × Terraform）**: 監査専用アカウントの S3 Object Lock（WORM）＋ Encrypt-Only KMS CMK（`kms:Decrypt` 非付与・Confused Deputy 対策）と、`terraform_remote_state` を使わない SSM Parameter Store 契約による **稼働中モノリスからの `0 to destroy`（EC2/ENI/VPC ID 不変）分割**を LocalStack `ENFORCE_IAM=1`（27 `terraform test` / 18 `expect_failures`）で毎回自動証明。
- **ゼロトラスト Amazon Bedrock ガバナンス（AWS AIP-C01 × Go）**: 4種 PrivateLink の Data/Control Plane 分離、`bedrock:GuardrailIdentifier` 固定強制、CloudTrail の盲点を埋める WORM Model Invocation Logging、および Go `bedrockguard` による FM 投入前 PII 文脈維持トークナイズ・`cachePoint` 順序検証・`RETURN_CONTROL` 人間承認ゲート。

---

### Technical Articles ([Zenn @jun1222](https://zenn.dev/jun1222))

- 🛡️ **[【Terraform】AWS課金0円でマルチアカウントWORM監査隔離とDestroy 0のState分割をCIで自動証明する](https://zenn.dev/jun1222/articles/terraform-worm-audit-zero-destroy-ci)**
