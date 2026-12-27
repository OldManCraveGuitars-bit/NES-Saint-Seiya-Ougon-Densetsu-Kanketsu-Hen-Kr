<p align="center">
  <img src="screenshots/title.png" alt="세인트 세이야 황금전설 완결편 한글 타이틀 화면" width="512">
</p>

# 세인트 세이야 황금전설 완결편 한글 패치 v0.8

패미컴 일본판 **聖闘士星矢 黄金伝説 完結編**의 비공식 한글 패치입니다. 성역 12궁을 지나는 이야기부터 엔딩까지 대사와 메뉴, 기술명을 한글로 옮겼습니다. 타이틀의 **이어 하기**에서 한글 16자로 진행 상황을 불러올 수 있습니다.

**[한글 패치 ZIP 다운로드](https://github.com/OldManCraveGuitars-bit/NES-Saint-Seiya-Ougon-Densetsu-Kanketsu-Hen-Kr/releases/download/v0.8/Saint-Seiya-2-KR-v0.8-BPS.zip)** · [v0.8 릴리스](https://github.com/OldManCraveGuitars-bit/NES-Saint-Seiya-Ougon-Densetsu-Kanketsu-Hen-Kr/releases/tag/v0.8) · [사용 안내](docs/guide.txt) · [전체 해시](docs/hashes.txt)

ZIP에 BPS 패치 두 종류와 오프라인 암호 도우미, 궁별 암호 모음, 사용 안내서가 들어 있습니다. 게임 ROM은 포함하지 않습니다.

## 패치 적용

| 사용 환경 | 패치 | 저장할 파일명 |
| --- | --- | --- |
| 일반 EverDrive N8용 · MMC5 | [S2KR5.bps](patches/S2KR5.bps) | `S2KR5.nes` |
| 매퍼 24 지원 기기용 · VRC6 | [S2KR24.bps](patches/S2KR24.bps) | `S2KR24.nes` |

1. 보유한 일본판 **완결편** 원본의 크기와 CRC32가 아래 첫 줄과 일치하는지 확인하세요.
2. BPS를 지원하는 패처에서 사용 기기에 맞는 패치 **한 개만** 골라 원본에 적용하세요.
3. 결과를 새 파일로 저장하고 패치 후 해시를 확인하세요. 에뮬레이터에서 실행하거나 팩의 SD 카드에 복사하면 됩니다.

## 패치 전후 해시

16바이트 iNES 헤더를 포함한 파일 전체를 기준으로 계산했습니다.

| 구분 | 파일 | 크기(바이트) | CRC32 |
| --- | --- | ---: | --- |
| 패치 전 · 일본판 | `Saint Seiya - Ougon Densetsu Kanketsu Hen (Japan).nes` | 262,160 | `69F8B20B` |
| 패치 후 · MMC5 | `S2KR5.nes` | 524,304 | `32848345` |
| 패치 후 · VRC6 | `S2KR24.nes` | 524,304 | `4780DE67` |

**SHA-256**

```text
Saint Seiya - Ougon Densetsu Kanketsu Hen (Japan).nes
fe279510f702c3b084ab347a618048e6ccd28f69ab39f26a85f73000b63093a0

S2KR5.nes
1283b77d76ae8677d536f4a5eb9f4566f7b74e12d79f11546a234ed1ea8a90da

S2KR24.nes
b20de6621518ef6d6f32785f0ae0979e5c8c43098d98c78782e6859ece17db1d
```

[파일별 해시 목록](docs/hashes.txt)에서 MD5와 SHA-1, BPS 두 파일의 해시도 확인할 수 있습니다.

## 게임 화면

<table>
<tr>
  <td align="center"><a href="screenshots/map.png"><img src="screenshots/map.png" alt="성역 12궁 지도" width="384"></a><br>성역 12궁 지도</td>
  <td align="center"><a href="screenshots/heroes.png"><img src="screenshots/heroes.png" alt="세이야와 동료들" width="384"></a><br>세이야와 동료들</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/stats.png"><img src="screenshots/stats.png" alt="캐릭터 능력치" width="384"></a><br>캐릭터 능력치</td>
  <td align="center"><a href="screenshots/field.png"><img src="screenshots/field.png" alt="금우궁으로 가는 길" width="384"></a><br>금우궁으로 가는 길</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/mu.png"><img src="screenshots/mu.png" alt="백양궁의 무우" width="384"></a><br>백양궁의 무우</td>
  <td align="center"><a href="screenshots/cloth.png"><img src="screenshots/cloth.png" alt="크로스 수리" width="384"></a><br>크로스 수리</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/taurus.png"><img src="screenshots/taurus.png" alt="금우궁의 알데바란" width="384"></a><br>금우궁의 알데바란</td>
  <td align="center"><a href="screenshots/cosmo.png"><img src="screenshots/cosmo.png" alt="세븐 센시즈 배분" width="384"></a><br>세븐 센시즈 배분</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/horn.png"><img src="screenshots/horn.png" alt="알데바란의 그레이트 혼" width="384"></a><br>알데바란의 그레이트 혼</td>
  <td align="center"><a href="screenshots/comet.png"><img src="screenshots/comet.png" alt="세이야의 페가수스 혜성권" width="384"></a><br>세이야의 페가수스 혜성권</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/battle.png"><img src="screenshots/battle.png" alt="쌍아궁의 전투 메뉴" width="384"></a><br>쌍아궁의 전투 메뉴</td>
  <td align="center"><a href="screenshots/dimension.png"><img src="screenshots/dimension.png" alt="슌의 이차원 탈출" width="384"></a><br>슌의 이차원 탈출</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/cancer.png"><img src="screenshots/cancer.png" alt="시류와 데스마스크의 대화" width="384"></a><br>시류와 데스마스크의 대화</td>
  <td align="center"><a href="screenshots/dragon.png"><img src="screenshots/dragon.png" alt="시류의 여산승룡패" width="384"></a><br>시류의 여산승룡패</td>
</tr>
<tr>
  <td align="center"><a href="screenshots/save.png"><img src="screenshots/save.png" alt="한글 암호 16자" width="384"></a><br>한글 암호 16자</td>
  <td align="center"><a href="screenshots/continue.png"><img src="screenshots/continue.png" alt="자음과 모음으로 암호 입력" width="384"></a><br>자음과 모음으로 암호 입력</td>
</tr>
</table>

## 한글 암호 16자로 이어 하기

백양궁을 통과하고 지도에서 **암호**를 선택한 뒤 START를 누르세요. 한 줄에 여덟 글자씩 두 줄이 나옵니다. 두 줄을 사진으로 찍거나 적어 두고 A를 누르면 지도로 돌아갑니다.

1. 타이틀에서 ↓로 **이어 하기**를 선택하고 START를 누르세요.
2. 위쪽 줄 왼쪽부터 한 글자씩 입력하세요. ← →로 자음과 모음을 고르고 A로 확정합니다. ‘별’은 **ㅂ → ㅕ → ㄹ** 순서입니다.
3. 받침을 물을 때 받침이 없으면 **−**를 고르세요. 묶음 사이의 여백은 자동으로 건너뜁니다. 마지막 글자를 입력하면 게임이 암호를 확인합니다.

B는 한 단계 취소, ↑ ↓는 글자 이동입니다. **다시 입력**이 뜨면 틀린 글자를 고치고 16칸이 모두 찬 상태에서 START를 누르세요. 빈칸이 있을 때 START를 누르면 타이틀로 돌아갑니다.

두 패치에서 같은 암호를 쓸 수 있습니다. ZIP에 든 `암호 도우미.html`을 브라우저로 열면 글자별 조작 순서를 볼 수 있습니다. [궁별 한글 암호 모음](docs/stage-passwords.txt)에는 금우궁부터 교황의 방으로 가는 길까지 두 번의 플레이에서 기록한 암호 24개가 있습니다.

## 확인한 범위

- 두 판에서 각각 본문 288개 항목, 475줄을 화면과 대조했습니다. 한글 폭은 8픽셀, 단어 사이는 4픽셀입니다.
- FCEUmm에서 두 판 모두 처음부터 엔딩까지 진행했습니다. 각 판에서 12개 구간의 암호를 받아 다른 판에서 같은 진행 상태로 복귀하는지 확인했습니다.
- Mesen과 Nestopia에서도 초반과 마지막 구간의 암호 입력과 복귀를 확인했습니다. 실물 패미컴과 호환팩에서는 아직 시험하지 못했습니다.

글꼴은 갈무리11 Condensed를 사용했습니다. [글꼴 라이선스](docs/Galmuri-OFL.txt) · [오류 제보](https://github.com/OldManCraveGuitars-bit/NES-Saint-Seiya-Ougon-Densetsu-Kanketsu-Hen-Kr/issues) · [1편 황금전설 한글 패치](https://github.com/OldManCraveGuitars-bit/NES-Saint-Seiya-Ougon-Densetsu-Kr)
