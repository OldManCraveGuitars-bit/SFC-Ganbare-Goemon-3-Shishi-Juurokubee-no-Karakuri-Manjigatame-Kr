# 힘내라 고에몽 3 비공식 한글판 v1.0 정식 버전

**슈퍼 패미컴 일본판 Rev 2 전용 · 한글화 기타 깎는 노인**

- [오프라인 패처와 IPS가 포함된 ZIP](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-3-Shishi-Juurokubee-no-Karakuri-Manjigatame-Kr/releases/download/v1.0/Goemon3-KR-v1.0.zip)
- [IPS 단독 파일](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-3-Shishi-Juurokubee-no-Karakuri-Manjigatame-Kr/releases/download/v1.0/Goemon3-KR-v1.0.ips)
- [게임 화면과 검수 범위](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-3-Shishi-Juurokubee-no-Karakuri-Manjigatame-Kr#게임-화면)

## v1.0에서 달라진 점

- **대사와 창 넘김** · v0.9와 비교해 대사 330건의 문구나 줄바꿈을 다듬었습니다. 화자가 바뀌는 시점을 조정하고 수련의 버튼 이름과 횟수가 창 사이에서 갈라지지 않게 했습니다.
- **지명과 용어** · 표지판, 관광사, 파일 선택 화면의 지명을 ‘카가미 타운’으로 통일했습니다. 닌닌 마을의 닌자 관련 표현도 정리했습니다.
- **금액 표시** · 임팩트전에서 얻는 ‘5냥’과 필드에서 소매치기에게 잃는 ‘−50냥’을 한글로 표시합니다.
- **대화와 단서** · 임팩트전의 말투를 다듬고 뱀 석상 수와 기술을 배우는 인물 등 진행에 필요한 정보를 보완했습니다.

## 적용 방법

배포 파일에는 패치와 사용 안내가 들어 있습니다. 게임 ROM은 포함하지 않습니다.

1. 직접 준비한 일본판 **Rev 2** 원본의 크기와 해시를 확인합니다. 512바이트 복사기 헤더가 없는 2,097,152바이트 파일이 필요합니다.
2. ZIP 압축을 풀고 `Goemon3-KR-v1.0.html`을 Chrome 또는 Edge에서 엽니다. 원본을 선택하면 패처가 SHA-256을 검사합니다.
3. **한글판 저장**을 누르고 새로 저장한 `Goemon3-KR-v1.0.sfc`를 에뮬레이터에서 엽니다. 파일 처리는 브라우저 안에서 끝나며 인터넷 연결이 필요 없습니다.

이미 IPS 패처가 있다면 IPS 파일만 받아 원본의 복사본에 한 번 적용해도 됩니다. 두 방식 중 하나만 사용하세요.

**v0.9에서 옮겨 오시는 분께**

v1.0 패치는 일본판 원본에 새로 적용하세요. 기존 한글판의 저장 파일을 백업한 뒤 복사본의 이름을 새 ROM에 맞춥니다. 예를 들어 저장 파일이 `.srm` 형식이면 `Goemon3-KR-v1.0.srm`을 사용합니다. 게임을 다시 실행하고 **여행 일기**에서 이어 하세요. 강제 저장 상태에는 예전 글자와 그림이 남아 있을 수 있습니다.

한글판은 32 KiB, 일본판은 8 KiB SRAM을 사용합니다. 각 버전의 저장 파일은 구분해 보관하세요.

## 패치 전후 해시

대상 파일은 `Ganbare Goemon 3 - Shishi Juurokubee no Karakuri Manjigatame (Japan) (Rev 2).sfc`입니다. 파일 이름이 달라도 아래 원본 SHA-256이 일치하면 적용할 수 있습니다.

| 항목 | 패치 전 · 일본판 Rev 2 | 패치 후 · 한글판 v1.0 |
| :--- | :--- | :--- |
| 크기 | 2,097,152바이트 | 4,194,304바이트 |
| CRC32 | `AF984BC1` | `56CF137E` |
| MD5 | `22cb2b6f488676bedb89baa051d94d56` | `fcc0fdfc66dd08b36b743025e7bef6ce` |

**패치 전 · 일본판 Rev 2**

```text
SHA-1    2732b810694880f9a388657ffb4cfb79d7d3ea7c
SHA-256  f536fdc34585ca1fd66dc984e7575b87e6258d5b7220e538fe8d8c07453c3d78
```

**패치 후 · 한글판 v1.0**

```text
SHA-1    accef3ac1e073cf00a722ad51393fc2f5df9249f
SHA-256  3f892ae6bc9d4d39e09360bc0ef709712d4c332a08e8b15040f50ba030367fad
```

**패치 파일 · Goemon3-KR-v1.0.ips**

```text
SHA-256  23626dd34f5ebcca36bc0048d8138fa9055f993bfdd38a880705afe5678abff6
```

[배포 파일의 SHA-256 목록](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-3-Shishi-Juurokubee-no-Karakuri-Manjigatame-Kr/releases/download/v1.0/SHA256SUMS.txt)

## 검수 범위와 제보

대사 데이터 922건의 제어 명령과 글자 폭을 확인했습니다. 일본판과 한글판의 창 수와 대기 위치를 대사별로 비교했고, 두 판 모두 기본 경로에서 1,729개 창으로 집계됐습니다. 패치 후 파일은 위 SHA-256으로 확인할 수 있습니다.

일부 분기는 대사를 따로 불러와 확인했습니다. 플레이 중 오역이나 화면 이상을 발견하시면 [이슈에 제보해 주세요](https://github.com/OldManCraveGuitars-bit/SFC-Ganbare-Goemon-3-Shishi-Juurokubee-no-Karakuri-Manjigatame-Kr/issues/new). **장소, 직전 행동, 에뮬레이터 이름과 버전, 화면 사진**을 함께 남겨 주시면 확인에 도움이 됩니다. ROM은 첨부하지 마세요.
