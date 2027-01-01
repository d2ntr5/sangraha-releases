# Sangraha 개인정보 처리방침

시행일: 2027-01-01

Sangraha(Apple TV · iPhone · iPad · Mac 동영상 플레이어)는 **개인정보를 수집하지 않습니다.** 개발자에게 오는 데이터가 없고, 분석 도구 · 광고 · 오류 보고 · 원격 설정이 없습니다.

## 다루는 데이터와 저장 위치

| 데이터 | 쓰는 곳 | 저장 위치 | 밖으로 보냄 |
|---|---|---|---|
| NAS 주소 · 사용자 이름 · 이름 | NAS 연결 | 이 기기의 앱 설정 | 그 NAS에만(연결할 때) |
| NAS 암호 | NAS 연결 | 이 기기의 키체인 | 그 NAS에만(연결할 때) |
| 연결한 폴더(카테고리) · 영상 목록 · 정보 파일(.nfo) · 그림 | 라이브러리 보여 주기 | 이 기기의 앱 설정 · 캐시(영상 파일은 바꾸지 않음. 번역 자막은 설정대로 영상 옆에, 영상 정보와 그림은 「NAS에 저장」을 고른 경우에만 영상 폴더에 만듦. 이미 있는 정보 파일은 「바꾸기」를 누른 경우에만 바꿈) | 아니요 |
| 내 목록 · 이어 보기 위치 · 본 회차 · 시리즈별 소리/자막 언어 · 오프닝 구간 · 고친 영상 정보 | 다음에 이어서 보기 | 이 기기의 앱 설정 | 아니요 |
| TMDB 토큰(넣은 경우만) | 영상 정보 찾기 | 이 기기의 키체인 | TMDB에만 |
| 작품 이름 · 연도 · 시즌 번호 · TMDB 작품 번호(TMDB 토큰을 넣은 경우만) | 포스터 · 한국어 제목 · 줄거리 · 출연 · 감독 찾기 | 받은 정보 · 그림은 이 기기의 캐시 | **TMDB(api.themoviedb.org)에 보냄** — 아래 참고 |
| Claude API 키(넣은 경우만) | 자막 · 회차 제목 · 작품 설명 번역 | 이 기기의 키체인 | Anthropic에만, 번역할 때 |
| 번역할 자막 글자(번역을 고른 경우만) | 자막을 한국어로 번역 | 번역 결과(.ko.srt)는 설정대로 영상 옆(NAS) 또는 저장 안 함 | **Anthropic(Claude API)에 보냄** — 아래 참고 |
| 작품 제목 · 시즌 · 회차 번호 · 원래 회차 제목(회차 제목 번역을 고른 경우만) | 회차 제목을 한국어로 번역 | 번역한 제목 · 직접 고친 제목은 이 기기의 키체인 | **Anthropic(Claude API)에 보냄** — 아래 참고 |
| 작품 제목 · 원제 · 작품 설명(작품 설명 번역을 고른 경우만) | 한국어가 아닌 설명을 한국어로 번역 | 번역한 설명은 이 기기의 캐시 | **Anthropic(Claude API)에 보냄** — 아래 참고 |
| 체험 모드(「NAS 없이 둘러보기」를 고른 경우) | 앱에 든 예시 영상 보여 주기 | 앱 안 예시 파일을 읽기만 함. 체험 중이라는 표시 · 그 이어 보기 기록은 이 기기의 앱 설정 | 아니요 |
| 로그(앱 · 라이브러리 · 재생 · 설정 변경 · 번역 · 멈춤 기록) | 문제를 찾을 때 | 이 기기의 앱 폴더 | 아니요(Mac에서 「로그 내보내기…」를 누르면 고른 곳에 파일로 저장할 뿐, 보내지 않음) |

## 영상 정보(TMDB)

- 사용자가 설정 › 영상 정보에 자기 TMDB 토큰을 넣었을 때만 TMDB에 묻습니다. 보내는 것은 파일 이름에서 정리한 작품 이름 · 연도 · 시즌 번호와 TMDB 작품 번호(폴더 이름 · 정보 파일에 적혀 있거나 TMDB에서 찾은 것)뿐이고, 파일 경로 · NAS 주소 · 영상은 보내지 않습니다.
- 배우와 감독 이름으로 찾을 수 있게, NAS의 정보 파일에 적힌 이름과 TMDB에서 작품 번호로 받은 이름을 이 기기에 모아 둡니다. 내 영상을 찾는 검색 칸에 친 글자는 이 기기 안에서만 쓰고 밖으로 보내지 않습니다. 영상 정보를 고치면서 「다른 작품 찾기」나 「찾기」에 친 제목만 TMDB에서 찾으려고 보냅니다.
- 이 제품은 TMDB API를 쓰지만 TMDB의 승인이나 인증을 받은 것은 아닙니다. TMDB 개인정보 처리방침: https://www.themoviedb.org/privacy-policy

## 자막 번역(Claude)

- 사용자가 자기 Claude API 키를 넣고 번역을 고를 때만, 고른 자막의 **글자**를 Anthropic의 Claude API(`api.anthropic.com`)로 보냅니다. 영상 · 소리 · 파일 이름 · 폴더 경로는 보내지 않습니다.
- 처음 번역할 때 Anthropic으로 보낼지 묻고, 허락한 뒤에만 보냅니다. 설정 › 정보 › 「번역 동의 거두기」로 허락을 거둘 수 있습니다.
- 보낸 글자는 사용자의 Anthropic 계정으로 처리되며 Anthropic의 약관과 개인정보 처리방침(https://www.anthropic.com/legal/privacy)을 따릅니다. 개발자는 그 글자를 받거나 볼 수 없습니다.

## 회차 제목 번역(Claude)

- 사용자가 자기 Claude API 키를 넣고, 설정에서 「회차 제목 AI 번역」을 켜거나 「제목 고치기」에서 「AI로 번역」을 누를 때만, **작품 제목(원제 포함) · 시즌 · 회차 번호 · 원래 회차 제목**을 Anthropic의 Claude API(`api.anthropic.com`)로 보냅니다. 영상 · 파일 이름 · 폴더 경로 · NAS 주소는 보내지 않습니다. 다만 영상 정보를 찾지 못한 작품은 작품 제목이 파일 · 폴더 이름에서 정리한 이름일 수 있습니다.
- 처음 보내기 전에 묻고, 허락한 뒤에만 보냅니다. 설정 › 정보 › 「번역 동의 거두기」로 거두면 자동 번역도 꺼집니다.
- 보낸 글자의 처리는 자막 번역과 같습니다(사용자의 Anthropic 계정, Anthropic의 약관). 개발자는 받거나 볼 수 없습니다.

## 작품 설명 번역(Claude)

- 사용자가 자기 Claude API 키를 넣고, 작품 화면에서 「한국어로 번역」을 누르거나 설정에서 「작품 설명 AI 번역」을 켤 때만, 한국어 설명이 없는 작품의 **제목(원제 포함) · 설명**을 Anthropic의 Claude API(`api.anthropic.com`)로 보냅니다. 영상 · 파일 이름 · 폴더 경로 · NAS 주소는 보내지 않습니다. 다만 영상 정보를 찾지 못한 작품은 작품 제목이 파일 · 폴더 이름에서 정리한 이름일 수 있습니다.
- 처음 보내기 전에 따로 묻고, 허락한 뒤에는 한국어 설명이 없는 작품을 열 때 저절로 보냅니다. 설정에서 끄거나, 설정 › 정보 › 「번역 동의 거두기」로 허락을 거둘 수 있습니다.
- 보낸 글자의 처리는 자막 번역과 같습니다(사용자의 Anthropic 계정, Anthropic의 약관). 개발자는 받거나 볼 수 없습니다.

## 지우기

- 설정 › 카테고리에서 카테고리를 빼면 그 카테고리의 목록 · 정보 · 그림 캐시를 지웁니다. 「정보 초기화」 · 「모든 카테고리 초기화」로 영상 정보(고친 · 번역한 회차 제목과 번역한 작품 설명 포함)만 지울 수 있습니다. 번역한 회차 제목만 지우려면 설정 › 영상 정보 › 「번역한 제목 모두 지우기」.
- 설정 › NAS 연결에서 NAS를 지우면 그 암호도 키체인에서 지웁니다. 토큰 · API 키는 각 설정 화면에서, 이어 보기 기록은 설정 › 정보에서 지웁니다. 로그 파일은 크기 상한을 넘으면 지우고 새로 씁니다.
- 설정 › NAS 연결 › 「체험 끝내기」를 고르면 체험 카테고리와 그 이어 보기 · 내 목록 기록을 지웁니다.
- Apple TV · iPhone · iPad에서는 앱을 지우면 앱 설정 · 캐시 · 로그도 함께 지워집니다. Mac에서는 앱을 휴지통에 버려도 `~/Library/Containers/io.github.d2ntr5.sangraha` 폴더와 키체인 항목이 남을 수 있습니다. 앱을 지우기 전에 설정에서 NAS와 API 키를 빼고, 앱을 지운 뒤 그 폴더를 지우면 모두 없어집니다.

문의: https://github.com/d2ntr5/sangraha-releases/issues

---

# Sangraha Privacy Policy

Effective: 2027-01-01

Sangraha (a video player for Apple TV, iPhone, iPad and Mac) **collects no personal data.** Nothing is sent to the developer, and there are no analytics, ads, crash reporting or remote configuration.

- Your NAS addresses and user names are stored in the app's settings on this device and NAS passwords in its keychain; they are sent only to that NAS when connecting. The app does not change the video files on your NAS. It adds files next to your videos only when you choose to: translated subtitles, and video information (.nfo) and images with "Save to NAS". An existing information file is changed only when you choose "Replace".
- "Browse without a NAS" (demo mode) only reads sample videos bundled in the app; nothing is sent anywhere. "End demo" in Settings › NAS removes the demo category and its watch history.
- Connected folders, the video list, My List, resume positions, watched episodes, per-series audio/subtitle languages, opening ranges, corrected video info and logs stay on this device.
- **Video information (TMDB):** only when you enter your own TMDB token, the app sends the title, year and season number derived from the file name and the TMDB id of the title (from the folder name or information file, or found on TMDB) to TMDB (api.themoviedb.org). File paths, NAS addresses and videos are not sent. To let you search by cast and director, names from your information files and from TMDB are kept on this device; what you type when searching your own library stays on this device. Only a title you type to find a match while fixing video info is sent, to look it up on TMDB. This product uses the TMDB API but is not endorsed or certified by TMDB.
- **Subtitle translation (Claude):** only when you enter your own Claude API key and choose to translate, the **text** of the chosen subtitle is sent to Anthropic's Claude API (`api.anthropic.com`). Video, audio, file names and folder paths are not sent. The app asks before sending for the first time and sends only after you allow it; you can withdraw this in Settings › About. The text is processed under your Anthropic account and Anthropic's terms and privacy policy (https://www.anthropic.com/legal/privacy); the developer never receives it.
- **Episode title translation (Claude):** only when you enter your own Claude API key and turn on "AI episode title translation" or press "Translate with AI", the series title (including the original title), season and episode numbers and the original episode titles are sent to Anthropic's Claude API. Video, file names, folder paths and NAS addresses are not sent; if no information was found for a series, its title may be derived from the file or folder name. The app asks before sending for the first time, and you can withdraw this in Settings › About. Edited and translated titles are stored in this device's keychain.
- **Video description translation (Claude):** only when you enter your own Claude API key and press "Translate to Korean" on a video page or turn on "AI description translation", the title (including the original title) and description of a video that has no Korean description are sent to Anthropic's Claude API. Video, file names, folder paths and NAS addresses are not sent; if no information was found for a video, its title may be derived from the file or folder name. The app asks separately before sending for the first time, and you can withdraw this in Settings › About. The translated description is kept in this device's cache.
- Tokens and API keys are stored in this device's keychain. You can delete categories, video info, NAS connections, tokens, keys and watch history in Settings at any time; a log file is deleted and started again when it passes its size limit. On Mac, "Export logs" only saves a file where you choose. On Apple TV, iPhone and iPad, deleting the app removes its settings, caches and logs. On Mac, the folder `~/Library/Containers/io.github.d2ntr5.sangraha` and keychain items may remain after you delete the app: remove your NAS and keys in Settings first, then delete that folder.

Contact: https://github.com/d2ntr5/sangraha-releases/issues
