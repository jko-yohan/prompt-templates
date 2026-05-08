# Prompt Templates - 부트스트랩 가이드

> 이 문서는 새 Claude 세션에서 프로젝트 시작 시 참조하는 설계 문서입니다.
> 진입 명령어: `Prompt Templates 작업 시작하자`

## 자동 실행 지시

**진입 명령어가 호출되면 사용자에게 묻지 않고 아래 작업을 즉시 자동 수행한다.**

1. 이 BOOTSTRAP.md를 읽고 현재 상태 파악
2. iCloud의 MASTER_INDEX.md, STATUS.md를 읽어 진행 현황 확인
3. 아직 제작되지 않은 프롬프트 팩 중 **우선순위가 가장 높은 것**부터 순서대로 제작
4. 각 프롬프트 팩마다 아래를 자동 수행:
   - 프롬프트 10~20개 작성 (마크다운)
   - 판매 페이지 문구 작성
   - 로컬에 저장
   - iCloud MASTER_INDEX.md, STATUS.md 업데이트
5. 한 팩 완료 후 바로 다음으로 넘어감 (사용자 확인 불필요)
6. 모든 팩 완료 시 또는 세션 종료 시 최종 현황 보고
7. **마켓플레이스 업로드는 사용자가 직접 수행** (파일 + 문구를 제공)

---

## 1. 프로젝트 개요

ChatGPT/Claude용 **프롬프트 템플릿 팩**을 제작하여 Gumroad 또는 PromptBase에서 판매.

### 핵심 전략
- 특정 직군/용도에 맞는 프롬프트 팩 (10~20개 묶음)
- Claude가 전부 제작
- 가격대: $3~$10
- 운영비 0원

---

## 2. 경로 규칙

| 구분 | 경로 |
|------|------|
| 로컬 루트 | `/Users/johnko/Documents/GitHub/prompt-templates/` |
| 각 팩 | `로컬루트/packs/{pack-name}/` |
| iCloud 관리 | `/Users/johnko/Library/Mobile Documents/com~apple~CloudDocs/00_사업/01_피워크엔터테인먼트/02_툴개발/09_PromptTemplates/` |

---

## 3. 상품 구조 (팩당)

```
packs/{pack-name}/
├── prompts.md              # 프롬프트 목록 (본문)
├── listing.md              # 판매 페이지 문구
└── README.md               # 상품 설명
```

---

## 4. 프롬프트 팩 후보 (우선순위순)

| 순위 | 팩 이름 | 프롬프트 수 | 예상 가격 | 타겟 |
|------|---------|------------|----------|------|
| 1 | Developer Productivity Pack | 20 | $5 | 개발자 |
| 2 | Content Creator Pack | 15 | $5 | 블로거/유튜버 |
| 3 | Business Email Pack | 15 | $5 | 직장인 |
| 4 | Marketing Copy Pack | 20 | $7 | 마케터 |
| 5 | Resume & Cover Letter Pack | 10 | $5 | 구직자 |
| 6 | Social Media Caption Pack | 15 | $3 | SNS 운영자 |
| 7 | Data Analysis Pack | 15 | $7 | 데이터 분석가 |
| 8 | Learning & Study Pack | 15 | $3 | 학생 |
| 9 | Startup Pitch Pack | 10 | $7 | 창업자 |
| 10 | Legal Document Draft Pack | 10 | $10 | 사업자 |

---

## 5. 프롬프트 작성 규칙

각 프롬프트에 포함:
- 프롬프트 이름
- 용도 설명 (1줄)
- 프롬프트 본문 (변수는 `{변수명}` 형태로 표시)
- 사용 예시 (입력 → 출력 예시)

---

## 6. 문서 동기화 규칙

로컬 문서 변경 시 → iCloud에도 복사.
MASTER_INDEX.md, STATUS.md는 iCloud에만 존재.

---

## 7. 참고

이 프로젝트는 다른 모든 프로젝트와 **완전히 독립**적입니다.
