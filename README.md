# public-ctu-aau-presentation

MegazoneCloud **CTU AI Architect Unit** 공개 발표 아카이브

라이브: https://mzc-ai-architect.github.io/public-ctu-aau-presentation/

---

## 📚 포함된 발표

| 제목 | 발표자 | 날짜 | 링크 |
|---|---|---|---|
| 매일 아침, AI가 정리해주는 클라우드 업계 동향 | 김보근 | 2026.04.29 | [`/ai-news-digest/`](./ai-news-digest/) |

---

## 🆕 새 발표 추가하기

1. repo 루트에 **발표명으로 디렉토리 생성**
   ```bash
   mkdir my-new-talk
   ```
2. 해당 디렉토리 안에 `index.html` 및 자산 배치 (이미지, 영상, 아이콘 등)
3. 루트 `index.html` 갤러리에 카드 한 줄 추가:
   ```html
   <a class="deck-card" href="my-new-talk/">
     <h3>발표 제목</h3>
     <div class="meta">발표자 · 날짜 · 한줄 요약</div>
   </a>
   ```
4. 위 표(`README.md`)에도 한 행 추가
5. `main`에 push → GitHub Pages가 **수 분 내 자동 배포**

---

## 🖥 로컬 미리보기

정적 HTTP 서버 필요 (iframe·canvas·비디오 등이 `file://`에선 정상 작동 안 함):

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

또는 VS Code **Live Server** / **Live Preview** extension.

---

## ⚙️ GitHub Pages 설정 (최초 1회)

1. repo 페이지 → **Settings → Pages**
2. **Source**: Deploy from a branch
3. **Branch**: `main` · Folder: `/ (root)`
4. Save → 몇 분 후 `https://mzc-ai-architect.github.io/public-ctu-aau-presentation/` 로 접속 가능

---

## 📝 발표 제작 가이드라인

- **reveal.js 기반** 권장 (`ai-news-digest/index.html` 참고)
- 다크 테마 유지 (갤러리와 톤 일관성)
- 단일 덱 **5MB 이하** 권장
- 외부 CDN(jsdelivr, unpkg 등)은 자유 사용 — 오프라인 필요 시 `vendor/` 로컬화 고려
- `<meta name="robots" content="noindex">` 권장 (검색 크롤링 제한)

### 🚫 포함 금지

- 고객사명·내부 URL·API 키·웹훅 URL
- 미공개 아키텍처 다이어그램·비공개 고객 데이터
- 타인 저작권 자산 (라이선스 확인 안 된 이미지/폰트)

---

## 📋 디렉토리 구조

```
public-ctu-aau-presentation/
├── index.html                 # 갤러리 랜딩
├── README.md
├── .gitignore
└── {deck-name}/               # 발표별 서브 디렉토리
    ├── index.html
    ├── images/
    ├── video/
    └── ... (각 덱 자산)
```

---

## ⚖️ 저작권

© 2026 CTU AI Architect Unit, MegazoneCloud. All rights reserved.

이 repository는 공개되어 있지만, 콘텐츠의 **무단 복제·배포·2차 사용은 금지**합니다. 개인 학습·참고 목적의 열람은 가능합니다.
