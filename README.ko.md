[![English](.github/assets/english-inactive.svg)](README.md) [![简体中文](.github/assets/chinese-inactive.svg)](README.zh-CN.md) [![日本語](.github/assets/japanese-inactive.svg)](README.ja.md) [![한국어 — 선택됨](.github/assets/korean-active.svg)](README.ko.md) [![Русский](.github/assets/russian-inactive.svg)](README.ru.md)

# Flan's BN Art Assets

[![온라인으로 보기](.github/assets/browse-ko.svg)](https://lettersama.github.io/Flan-s-BN-Art-Assets/?lang=ko)

**Flan's BN** 게임에 사용된 픽셀 아트를 모았습니다. 온라인과 오프라인에서 모두 사용할 수 있는 도감은 한국어, 영어, 중국어 간체, 일본어, 러시아어를 지원합니다.

**PNG 이미지 4,808개**, **Aseprite 원본 8개**, **연출 데이터 5개**가 들어 있습니다. 게임 장면 8개와 실행 중에 파일을 불러오는 코드에서 참조를 추적하고 Unity 빌드 보고서와 대조해 관련 없는 실험용 에셋을 제외했습니다. 파일 이름과 스프라이트 시트는 원본 그대로입니다.

![카구야 장면에서 수면 위에 비치는 달빛](04%20Paper%20Theater/Events/Ev167_Kaguya/Ev167_void_moon_floor.png)

## 에셋 받기

### 방법 1 · ZIP 다운로드

1. [전체 에셋 다운로드](https://github.com/lettersama/Flan-s-BN-Art-Assets/archive/refs/heads/main.zip)
2. 압축을 모두 풀어 주세요. `index.html`과 번호가 붙은 폴더 8개는 같은 위치에 두세요.

### 방법 2 · GitHub 저장소 복제

```sh
git clone https://github.com/lettersama/Flan-s-BN-Art-Assets.git
```

## 도감 사용법

위의 ‘온라인으로 보기’ 버튼을 눌러 도감을 열 수 있습니다. 오프라인에서는 압축을 푼 폴더의 `index.html`을 브라우저에서 여세요. Unity는 필요하지 않습니다. 화면 상단에서 언어를 바꿔도 현재 폴더와 필터가 유지됩니다.

- <kbd>D</kbd> 키로 **폴더 바로가기**를 열고 `Ev163`을 입력하면 해당 이벤트의 무대 배경과 소품을 찾을 수 있습니다.
- <kbd>/</kbd> 키로 검색창으로 이동하세요. 카드 이름, 캐릭터 이름, 파일 이름을 다섯 언어로 검색할 수 있습니다.
- 스프라이트 시트를 열면 한 프레임씩 볼 수 있습니다. <kbd>←</kbd>와 <kbd>→</kbd> 키로 파일을 이동하고 <kbd>Esc</kbd> 키로 미리보기를 닫으세요.

## 폴더 바로가기

| 폴더 바로가기 | 파일 수 |
| --- | ---: |
| [01 캐릭터](01%20Characters/) | 224 |
| [02 카드](02%20Cards/) | 1124 |
| [03 본편과 저택](03%20Story%20and%20Mansion/) | 363 |
| [04 종이 극장](04%20Paper%20Theater/) | 1916 |
| [05 삽화와 컷신](05%20Illustrations%20and%20Cutscenes/) | 143 |
| [06 UI와 아이콘](06%20UI%20and%20Icons/) | 391 |
| [07 전투와 효과](07%20Battle%20and%20Effects/) | 655 |
| [08 연출 데이터](08%20Sequence%20Data/) | 5 |

[에셋 목록](Asset-Manifest.csv)에는 원래 경로, 이미지 크기, SHA-256 해시가 있습니다. [슬라이스 좌표](Sprite-Slices.csv)에는 파일 697개의 스프라이트와 프레임 총 7,405개가 기록되어 있습니다. 좌표는 이미지의 왼쪽 위를 기준으로 하며 단위는 픽셀입니다.

## 라이선스

[MIT](LICENSE)

동방 프로젝트와 등장인물의 권리는 상하이 앨리스 환악단에 있습니다. 제삼자의 저작물에는 각 저작물의 라이선스가 적용됩니다.
