# 루돌프는 참지 않아! · Rudolph's Rage

크리스마스 이브, 화가 잔뜩 난 루돌프와 함께 썰매를 몰아 아이들의 소원 선물을 굴뚝으로 배달하는 3D 캐주얼 비행 게임입니다.
Unity 6 (URP) WebGL 빌드입니다.

## 플레이
- 웹 브라우저(Chrome / Edge / Firefox 최신 버전, 데스크톱 권장)에서 페이지를 열고 게임 화면을 클릭하세요.
- 메인 메뉴의 **데모 모드**를 누르면 자동 시연을 볼 수 있습니다. 아무 키나 누르면 메인 메뉴로 돌아옵니다.

## 조작
| 키 | 동작 |
|---|---|
| W / S · A / D | 전진·감속 / 회전 |
| Space / X (또는 Ctrl) | 상승 / 하강 |
| Shift · Q | 부스터 · 급제동 |
| Tab 또는 M | 소원 편지(미션) |
| 1–0 · E | 선물 선택 · 투하 |
| R · C | 위치 복구 · 카메라 초기화 |
| Esc 또는 P | 일시정지 |
| 마우스 · 휠 | 시점 · 확대/축소 |

## 저장소 구성
이 저장소는 배포용 WebGL 빌드 결과물입니다 (`index.html`, `Build/`, `TemplateData/`, `vercel.json`).
`vercel.json`은 Brotli로 미리 압축된 Unity 파일에 `Content-Encoding: br` 헤더를 붙입니다. 로더에 압축 해제 폴백도 들어 있어 헤더가 없어도 실행됩니다.

## 크레딧 · 라이선스
- 한글 폰트: NanumGothic — SIL Open Font License 1.1 (NHN Corporation)
- 오디오 출처와 라이선스는 원본 프로젝트의 `AUDIO_LICENSES.md`를 따릅니다.
