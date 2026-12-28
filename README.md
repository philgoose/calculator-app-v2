# calculator-app-v2

양자·데이터 화면을 결합한 교육용 계산기 시연 프로젝트입니다.

## 실행
`index.html`을 브라우저에서 엽니다. 원본은 외부 CDN의 스타일·차트 라이브러리를 사용하므로 일부 기능에는 인터넷 연결이 필요합니다.

## 보완 내용
- 0 나누기·유효하지 않은 나머지 연산 및 결과 표시 보완\n- 그릭·헤징 지표를 교육용 가상 데이터로 분명히 표시

외부 AI API 또는 실시간 시장 검증과 연결되어 있지 않습니다. 투자 판단용이 아닙니다. 실제 브라우저/CDN 테스트는 별도로 필요합니다.

관련: [Basic](https://github.com/philgoose/calculator-basic) · [V1](https://github.com/philgoose/calculator-app-v1) · [V2](https://github.com/philgoose/calculator-app-v2) · [V3](https://github.com/philgoose/calculator-app-v3)

## 2026-12-28 · 사용자 중심 개선

사칙연산과 가상 그릭·민감도 모델을 학습합니다.

**[사용 안내 및 직접 검수 도구 열기](guide.html)** — 단계별 시나리오, 검수 체크리스트, 검수 TXT 내려받기.

### 실제 사용 흐름
1. 기초 계산
2. 변수 변경
3. 곡선 변화 확인
4. 입력 가정 기록

### 검수할 항목
- [ ] 0 나누기
- [ ] 비정상 나머지
- [ ] 그래프 축·단위
- [ ] 가상 데이터

### 사용 범위
실제 모델 가격이나 투자 권고가 아닙니다.

공식 원문 확인: [KRX 정보데이터시스템](https://data.krx.co.kr/) · [금융감독원 DART](https://dart.fss.or.kr/)

### UI/UX 참고 자료
- [Primer CSS](https://github.com/primer/css) — 디자인 토큰과 명확한 컨트롤 계층 참고 (MIT).
- [Tabler](https://github.com/tabler/tabler) — 반응형 대시보드·카드·상태 표시 패턴 참고.
- [W3C WCAG 2.2: Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible), [Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum) — 키보드 초점과 조작 대상 크기 참고.

위 자료의 설계 원칙만 참고하여 자체 코드를 작성했으며 원본 UI·이미지·라이브러리 코드의 복제나 새로운 외부 의존성 추가는 하지 않았습니다.

