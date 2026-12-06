# 🐾 집사 가계부 & 돌봄 체크

<p align="center">
  <img src="icon.png" width="140" alt="집사 가계부 아이콘">
</p>

반려동물에게 쓰는 돈과 돌봄 일정을 한 화면에서 관리하는 미니앱입니다.
외부 라이브러리나 서버 없이 **단일 HTML 파일**로 동작하고, 모든 기록은 브라우저 `localStorage`에 저장됩니다.

**▶ 데모: https://hwiparkkk.github.io/jipsa-ledger/**

## 화면 구성

| 탭 | 내용 |
|---|---|
| 홈 | 이번 달 지출 요약, 최근 내역, 다가오는 돌봄 일정 |
| 내역 & 리포트 | 카테고리별 지출 목록·필터, 월별 리포트, CSV 내보내기 |
| 아이들 관리 | 반려동물 프로필(이름·종·생일·몸무게) 등록과 수정 |
| 돌봄 & 설정 | 예방접종·병원·미용 등 돌봄 일정 관리, 데이터 초기화 |

## 특징

- **단일 파일**: `index.html` 하나로 실행 — 빌드 도구도, 의존성도 없습니다.
- **로컬 저장**: 입력한 기록은 서버로 전송되지 않고 브라우저에만 남습니다.
- **모바일 우선**: 390×844 기준으로 설계한 카드형 UI, 다크 모드 대응.
- **접근성**: 큰 글씨 모드, 키보드 포커스 표시, 버튼별 aria-label.
- **Pretendard 폰트 내장**: 오프라인에서도 동일한 화면.

## 실행 방법

```bash
# 1) 파일 그대로 열기
open index.html        # macOS
# Windows는 index.html 더블클릭

# 2) 로컬 서버 (localStorage 동작이 더 확실)
python3 -m http.server 8000
# → http://localhost:8000
```

`index.html?fresh=1`로 열면 저장된 기록을 지우고 예시 데이터로 다시 시작합니다.

## 기술

HTML · CSS · Vanilla JavaScript (ES6) · localStorage · GitHub Pages

---

데모용 공개 버전으로, 실제 사용 기록이나 개인정보는 포함되어 있지 않습니다.
