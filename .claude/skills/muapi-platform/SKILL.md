---
name: muapi-platform
version: 0.1.0
description: Setup and utility scripts for muapi.ai — configure API keys, test connectivity, and poll for async generation results
---

> **설치 위치 안내:** 이 스킬의 스크립트·참고 파일은 `.claude/muapi-skills/core/platform/` 에 있습니다. 아래 본문의 상대 경로(`scripts/…`, `core/…` 등)는 그 폴더(코어 경로는 `.claude/muapi-skills/`) 기준으로 실행하세요. 결과물은 `.claude/muapi-skills/media_outputs/` 에 저장됩니다. API 키: 환경변수 `MUAPI_API_KEY`.

# ⚙️ MuAPI Platform Utilities

**Setup and polling utilities for the muapi.ai platform.**

Configure your API key, verify connectivity, and poll for async generation results.

## Available Scripts

| Script | Description |
| :--- | :--- |
| `setup.sh` | Configure API key, show config, test key validity |
| `check-result.sh` | Poll for async generation results by request ID |

## Quick Start

```bash
# Save your API key
bash setup.sh --add-key "YOUR_MUAPI_KEY"

# Show current configuration
bash setup.sh --show-config

# Test API key validity
bash setup.sh --test

# Poll for a result (waits for completion)
bash check-result.sh --id "your-request-id"

# Check once without polling
bash check-result.sh --id "your-request-id" --once
```

## Requirements

- `curl`
