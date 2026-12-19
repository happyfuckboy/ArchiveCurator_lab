# Archive Curator

**쌓인 영상 폴더를, 중복 빼고 분류해서, 바로 꺼내 보는 Windows 프로그램**

[내려받기](https://github.com/happyfuckboy/ArchiveCurator_lab/releases/latest) · [English](#english)

![감상](images/watch.jpg)

## 다섯 개의 탭
| 탭 | 하는 일 |
|---|---|
| [감상](#감상) | 남긴 영상을 골라 보기 |
| [훑어보기](#훑어보기) | 새 영상을 남길지 버릴지 정하기 |
| [영상비교](#영상비교) | 겹치는 영상 정리하기 |
| [들일 목록](#들일-목록) | 폴더를 정해 옮기기 |
| [보관함](#보관함) | 내 영상 전체를 표로 관리 |

**쓰는 순서:** 훑어보기 → 들일 목록 → 보관함 → 감상 (겹치는 영상이 있으면 영상비교)

앱 안에서는 위쪽 **?** 버튼을 누르면 지금 탭의 사용 순서가 뜹니다.

## 감상
![감상](images/watch.jpg)

1. 왼쪽 **분류**(태그 · 배우 · 장르 · 별점)를 눌러 범위를 좁힙니다.
2. 목록의 카드를 누르면 바로 재생됩니다. 위 검색칸으로 찾을 수도 있습니다.
3. 좋았던 장면은 영상을 오른쪽 클릭해 저장하고, 아래 장면 줄에서 다시 봅니다.

| 마우스 (영상 위) | 동작 |
|---|---|
| 왼쪽 클릭 | 누른 위치로 이동 |
| 왼쪽 두 번 | 즐겨찾기 |
| 가운데 버튼 | 다음 영상 |
| 오른쪽 클릭 | 장면 저장 |
| 오른쪽 끝을 누르고 있기 | 2배속 |
| 휠 | 음량 |
| Ctrl+휠 · 수평 휠 | 확대 · 축소 |
| 두 버튼 동시 | 전체화면 |

버튼: 범위(목록 / 보관함) · 재생 방식(랜덤 / 순서 / 한 개 반복) · 이전 · 재생 · 다음 · 휴지통 · 되돌리기 · 닫기 · 배속 · 자막(CC) · 전체화면

## 훑어보기

![훑어보기](images/review.jpg)
1. **＋** 로 새 영상 파일이나 폴더를 불러옵니다. 자주 쓰는 폴더는 **폴더 지정** 뒤 **새로고침**.
2. 영상을 **오른쪽으로 끌면 합격**(들일 목록으로), **왼쪽으로 끌면 임시휴지통**으로 갑니다.
3. 잘못 보냈으면 오른쪽 클릭이나 되돌리기 버튼.

| 마우스 (영상 위) | 동작 |
|---|---|
| 끌기 → | 합격 |
| 끌기 ← | 임시휴지통 |
| 클릭 | 누른 위치로 이동 |
| 오른쪽 클릭 | 되돌리기 |
| 오른쪽 끝을 누르고 있기 | 2배속 |
| 휠 | 음량 |

## 영상비교
![영상비교](images/compare.jpg)

1. 비교할 곳(보관함 · 파일 · 폴더)을 고르고 **분석**을 누릅니다.
2. 겹치는 영상끼리 묶이고, 화질이 좋은 쪽에 **★ 추천**이 붙습니다.
3. **Pick**은 남기기, **Drop**은 임시휴지통입니다.

| 버튼 | 동작 |
|---|---|
| 모두 남기기 | 묶음을 전부 남기고 다음으로 |
| 자동 정리 | 추천 기준으로 한꺼번에 정리 |
| 되돌리기 | 방금 고른 것 취소 |
| 전부 재생 | 묶음을 나란히 재생 (Space 멈춤, ← → 10초) |
| 소리 검사 | 소리까지 비교 |

## 들일 목록
![들일 목록](images/sort.jpg)

1. **중복 검사**로 보관함에 이미 있는 영상을 거릅니다.
2. 영상을 고르고 **어디로**에 폴더 이름을 적거나 추천에서 고른 뒤 **Enter**.
3. 아래 이동 버튼으로 한 번에 옮깁니다. 같은 이름의 자막 파일도 함께 갑니다.

## 보관함
![보관함](images/library.jpg)

- 상태 필터와 검색으로 찾습니다.
- **새 파일 확인**: 폴더에 새로 넣은 영상을 등록합니다.
- **문제 영상**: 깨졌거나 읽을 수 없는 파일.
- **관리**: 보관함 폴더와 데이터 관리.

## 단축키 (설정에서 바꿀 수 있음)
| 키 | 동작 |
|---|---|
| Space | 재생 · 일시정지 |
| N | 다음 영상 (감상) |
| ← → | 건너뛰기 (감상) |
| F11 / Esc | 전체화면 / 빠져나오기 |
| M | 음소거 |
| C · X · Z | 배속 +0.1 · −0.1 · 1배 |
| < · > | 자막 싱크 −0.5초 · +0.5초 |

## 파일은 안전한가
- 지운 영상은 바로 없어지지 않고 그 드라이브의 `임시휴지통` 폴더로 갑니다. 되돌리기도 있습니다.
- DB와 설정은 내 PC의 `%APPDATA%\ArchiveCurator`에만 저장됩니다.

## 설치
1. [Releases](https://github.com/happyfuckboy/ArchiveCurator_lab/releases/latest)에서 zip을 받아 원하는 곳에 풉니다. 폴더째 두고 씁니다.
2. `ArchiveCurator.exe`를 실행합니다.
3. "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누릅니다. 서명하지 않은 개인 프로그램이라 처음 한 번 뜹니다.
4. **보관함 폴더 고르기**를 눌러 영상 폴더를 고릅니다.

Windows 10/11 64비트 · 설치 과정 없음 · 지울 때는 프로그램 폴더와 `%APPDATA%\ArchiveCurator` 삭제

## 버그 제보 · 후원
- 버그와 건의: [Issues](https://github.com/happyfuckboy/ArchiveCurator_lab/issues)
- 후원: [Ko-fi](https://ko-fi.com/greatgut)

## 함께 든 것
mpv (LGPL) · FFmpeg (LGPL) · Galmuri11 · 나눔고딕 (OFL). 라이선스 전문은 각 폴더와 설정 → 정보 탭에 있습니다.

---

## English
**Organize and watch your video library on Windows.** Five tabs: **Watch** (play what you kept), **Review** (drag right to keep, left to trash), **Compare** (find duplicates by picture and sound), **Intake** (choose folders and move in one go; subtitles follow), **Library** (everything in one table). Press **?** in the app for the steps of the current tab. Removed files go to a temporary trash folder on the same drive. Your database stays on your PC (`%APPDATA%\ArchiveCurator`).

Download the zip from [Releases](https://github.com/happyfuckboy/ArchiveCurator_lab/releases/latest), unzip, and run `ArchiveCurator.exe`. If "Windows protected your PC" appears, choose **More info → Run anyway** (unsigned app). Korean and English UI.
