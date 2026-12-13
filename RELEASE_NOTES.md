# 힘내라 고에몽 3 한글패치 v0.9

**슈퍼 패미컴 일본판 Rev 2 전용 · 한글화 기타 깎는 노인**

- [오프라인 패처와 IPS가 포함된 ZIP](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-3-Shishi-Juurokubee-no-Karakuri-Manjigatame-Kr/releases/download/v0.9/Goemon3-KR-v0.9.zip)
- [IPS 단독 파일](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-3-Shishi-Juurokubee-no-Karakuri-Manjigatame-Kr/releases/download/v0.9/Goemon3-KR-v0.9.ips)
- [게임 화면과 검수 범위](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-3-Shishi-Juurokubee-no-Karakuri-Manjigatame-Kr#게임-화면)

게임 ROM은 포함하지 않습니다.

## 적용 방법

1. 직접 준비한 일본판 **Rev 2** 원본의 크기와 해시를 확인합니다. 512바이트 복사기 헤더가 없는 2,097,152바이트 파일이 필요합니다.
2. ZIP 압축을 풀고 `Goemon3-KR-v0.9.html`을 Chrome 또는 Edge에서 엽니다. 원본을 선택하면 패처가 SHA-256을 검사합니다.
3. **한글판 저장**을 누르고 새로 저장한 `Goemon3-KR-v0.9.sfc`를 에뮬레이터에서 엽니다. 파일 처리는 브라우저 안에서 끝나며 인터넷 연결이 필요 없습니다.

이미 IPS 패처가 있다면 IPS 파일만 받아 원본의 복사본에 한 번 적용해도 됩니다. 두 방식 중 하나만 사용하세요.

**저장 파일 주의** · 한글판은 32 KiB, 일본판은 8 KiB SRAM을 씁니다. 기존 저장 파일을 먼저 백업하고 한글판과 일본판에 서로 다른 파일 이름을 사용하세요. 이전 한글판에서 넘어올 때는 게임을 새로 실행한 뒤 여행 일기를 불러오세요. 에뮬레이터의 강제 저장 상태를 열면 예전 글자나 그림이 남을 수 있습니다.

## v0.9 주요 내용

- **대사** · 12×12 한글 글꼴과 6픽셀 공백을 적용했습니다. 대사가 다음 줄이나 다음 창으로 이어질 때 화자명 뒤의 본문 시작점에 맞췄습니다.
- **메뉴와 전투** · 기록 선택, 여행 일기, 장비와 아이템, 지도, 임팩트 전투의 상태 표시를 한글로 옮겼습니다.
- **타이틀과 간판** · 타이틀 로고와 세로 부제를 다시 그렸습니다. ‘여행’은 두 폭의 천 가운데에 한 번만 적고, ‘여관’은 천의 주름과 간판이 깜박이는 세 단계에 맞춰 표시했습니다.
- **색상 수정** · 방어막 앞과 설원 등에서 대화가 시작될 때 배경과 상태 표시의 색이 뒤바뀌던 문제를 수정했습니다.

## 패치 전후 해시

| 항목 | 패치 전 · 일본판 Rev 2 | 패치 후 · 한글판 v0.9 |
| :--- | :--- | :--- |
| 크기 | 2,097,152바이트 | 4,194,304바이트 |
| CRC32 | `AF984BC1` | `8CD92EEF` |
| MD5 | `22cb2b6f488676bedb89baa051d94d56` | `e56ddd73e9bb1e99e92e937cf71665f9` |

**패치 전 · 일본판 Rev 2**

```text
SHA-1    2732b810694880f9a388657ffb4cfb79d7d3ea7c
SHA-256  f536fdc34585ca1fd66dc984e7575b87e6258d5b7220e538fe8d8c07453c3d78
```

**패치 후 · 한글판 v0.9**

```text
SHA-1    17efe9ee6d040bc8ab3e941e51e7b0021e1c6f05
SHA-256  70659ad69e79366bbbcbb305e76b5f9edfe8beb25faf69bff1d566132fb855ef
```

**패치 파일 · Goemon3-KR-v0.9.ips**

```text
SHA-256  1bb8a3e5323cab33cc40f1863afab520aa883a797ca9574bef54d08e0361fe5a
```

공개 검수판으로, 일부 분기 대사는 별도 출력 시험으로 확인했습니다. 문제를 발견하시면 [이슈](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-3-Shishi-Juurokubee-no-Karakuri-Manjigatame-Kr/issues/new)에 장소와 진행 상황을 알려 주세요.
