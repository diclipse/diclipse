# Heygen Fullscreen Embed (Blank)
이 패키지를 Vercel의 **Upload(드래그/ZIP 업로드)**로 배포하면 됩니다.

## 사용법
1) `index.html` 안의 `<iframe src="...">` 의 `share=...` 값을 본인 Heygen 공유 URL의 `share=...`로 교체하세요.
2) 하단 워터마크 덮개는 CSS 변수 `--logo-url` 로 이미지 경로를 교체할 수 있습니다.
3) 좌측 상단에는 **세션 초기화** 버튼(iframe 리로드), `+`/`-` 줌 버튼이 있습니다.
4) 확대/이동은 CSS 변수로 조정합니다.
   - `--z` : 확대배율(예: 1.28)
   - `--tx`, `--ty` : `px` 단위 평행이동 (필요 없으면 0px)
5) 모바일/키오스크에서 **더블탭**하면 확대 토글(1 ↔ 1.28).

## 배포
- Vercel 대시보드 → Add New → Project → Upload → 이 ZIP 업로드 → Deploy
- 환경변수 필요없음 (API 미사용, 순수 임베드)

## 주의
- API 키를 직접 클라이언트에 넣지 마세요. 필요 시 서버리스 함수로 프록시 구성 권장.
