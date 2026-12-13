# 고양시 바닥경기 체온계: 얼어붙은 골목의 기록

고양신문 데이터 저널리즘 인터랙티브 특집 정적 배포 저장소입니다.

- **원본 빌드:** `../goyang_thermometer.html` (`09_build_concept1_html.py` 산출물)
- **배포 파일:** `public/index.html` (단일 HTML, 외부 데이터 API 호출 없음)
- **Cloudflare Workers 설정:** `wrangler.jsonc` (`assets.directory: "./public"`, Deploy command: `npx wrangler deploy`)
- **분석 범위:**
  - 국세청 사업자 통계 (2022~2025 연간 / 2026.09 100대 생활업종)
  - 경기도 상권정보 124개 상권 추정매출·결제건수 (2022년 1분기~2025년 2분기)
  - 소상공인시장진흥공단 상가업소 전수 대조 (2025.06→2026.09, 44개 행정동)
  - 국민연금 사업장 탈퇴·생존·고용 현황 (2026.01~10, 11.23 공표)
  - 한국부동산원 집합상가 공실률 (2026년 3분기)
