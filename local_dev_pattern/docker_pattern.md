# ローカル環境の構築パターンメモ

```
project-root/
├── local-development/       ← 共通インフラ（永遠に動かし続ける）
│   ├── docker-compose.yml
│   ├── services:
│   │   ├── mysql (MariaDB)
│   │   ├── redis
│   │   ├── nginx-proxy (jwilder)
│   │   └── acme-companion
│   └── network: local-dev-net
│
├── web/                     ← アプリ1
│   ├── docker-compose.yml   ← depends_on: local-development
│   └── network: local-dev-net
│
├── api/                     ← アプリ2
│   ├── docker-compose.yml
│   └── network: local-dev-net
│
└── batch/                   ← バッチアプリ
    ├── docker-compose.yml
    └── network: local-dev-net
```