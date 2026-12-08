# 영상 제작 작업 가이드 (Claude Code용)

이 저장소는 [Anil-matcha/Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI)의 포크입니다.
영상·이미지 생성은 모두 **MuAPI(muapi.ai)** 를 통해 이뤄지며, API 키와 크레딧이 필요합니다.

## 1. 최초 1회 준비

```bash
# 1) 서브모듈 포함 의존성 설치 + 패키지 빌드
npm run setup

# 2) muapi CLI 설치 (npm 설치가 실패하면 pip 사용)
pip install muapi-cli        # 또는: npm install -g muapi-cli

# 3) API 키 설정 (https://muapi.ai 에서 발급)
export MUAPI_API_KEY="발급받은_키"      # Windows PowerShell: $env:MUAPI_API_KEY="발급받은_키"
muapi auth configure --api-key "$MUAPI_API_KEY"
```

## 2. 웹 스튜디오 실행 (GUI)

```bash
npm run dev    # http://localhost:3000/studio
```

## 3. Claude Code로 영상 만들기 (스킬)

`.claude/skills/` 에 MuAPI 스킬 33개가 설치돼 있어, 이 폴더에서 `claude` 를 실행하면 자동으로 인식됩니다.
스크립트 원본은 `.claude/muapi-skills/` 에 있고, 결과물은 `.claude/muapi-skills/media_outputs/` 에 저장됩니다.

자주 쓸 스킬:

| 목적 | 스킬 |
|---|---|
| 모델 검색·가격 확인·실행 | `muapi-models` |
| 텍스트/이미지 → 영상 기본 | `muapi-media-generation` |
| 시네마틱 연출(카메라·조명) | `muapi-cinema-director`, `muapi-seedance-2` |
| 스토리 영상(캐릭터 일관성) | `muapi-character-story-video`, `muapi-storyboard` |
| 쇼츠·릴스 | `muapi-youtube-shorts`, `muapi-social-media-video`, `muapi-ai-clipping` |
| 제품 광고 | `muapi-product-ad-cinematic`, `muapi-product-video-ad-maker`, `muapi-ugc-video-factory` |
| 뮤직비디오 | `muapi-music-video` |
| 썸네일 | `muapi-youtube-thumbnail` |
| 립싱크·편집 | `muapi-media-editing` |

예시 요청: "seedance-2로 비 오는 서울 밤거리 10초 시네마틱 영상 9:16으로 만들어줘"

## 4. 주의

- 생성할 때마다 MuAPI 크레딧이 차감됩니다. 실행 전 `muapi account` 로 잔액, `muapi-models` 스킬로 가격을 확인하세요.
- API 키는 커밋하지 마세요(환경변수로만 사용).
- 스킬 출처: [SamurAIGPT/muapi-skills](https://github.com/SamurAIGPT/muapi-skills) (MIT, `.claude/muapi-skills/LICENSE`)
