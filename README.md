# siru-updates

siru (시루매크로) 자동 업데이트 배포 저장소입니다.

이 저장소에는 **프로그램 파일만** 올라갑니다. 앱은 켜질 때 아래 주소를 읽어
새 버전이 있으면 zip 을 받아 SHA-256 을 확인한 뒤, 앱을 끌 때 교체합니다.

- 매니페스트: https://github.com/wkdwnghh13-star/siru-updates/releases/latest/download/update.json
- 형식: `{"version": "1.28", "url": "…/siru_v1.28.zip", "sha256": "…", "size": 48525866, "notes": "…"}`

## 릴리스 목록

| 버전 | 파일 | 비고 |
|---|---|---|
| v1.28 | siru_v1.28.zip | 발판이 끊겨도 걷기 · 켤 때마다 업데이트 확인 |
| v1.27 | — | (릴리스로 올리지 않음) |

⚠ 공개 저장소이므로 빌드를 누구나 내려받을 수 있습니다. 판매를 시작하면 앱의
`config.json` → `update.url` 만 사설 서버 주소로 바꾸면 됩니다(코드 수정 없음).
