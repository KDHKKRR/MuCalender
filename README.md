# MuCalender · 내 청취 달력

스포티파이 재생 기록을 달력으로 보여 주는 웹페이지예요. 날마다 가장 많이 들은 곡의 앨범 커버로 칸이 채워지고, 날짜를 누르면 그날 들은 곡이 순서대로 나와요.

**바로 쓰기 → https://kdhkkrr.github.io/MuCalender/**

## 할 수 있는 것
- **달력 보기**: 하루 한 칸, 그날 가장 많이 들은 곡의 앨범 커버
- **하루 상세**: 많이 들은 곡 순위, 들은 순서(시작 시각 · 곡 · 곡 길이)
- **곡 상세**: 재생 횟수, 들은 시간, 처음/마지막으로 들은 날, 주별 재생 그래프, 주로 듣는 시간대, 좋아요·플레이리스트 저장 여부
- **새 곡 발견율**: 칸 오른쪽 위의 링. 그날 들은 곡 중 처음 들은 곡의 비율
- **검색**: 곡이나 가수를 찾으면 그 곡을 들은 날이 표시돼요
- **필터**: 30초 미만 재생, 자는 동안 틀어 둔 재생 빼기
- **이미지로 저장**: PC에서는 달력과 날짜별 대표곡 목록, 휴대폰에서는 화면 크기에 맞춘 배경화면

## 사용 방법
1. 스포티파이 [개인정보 보호 설정](https://www.spotify.com/account/privacy/)에서 데이터를 요청해요.
   - **전체 스트리밍 내역**(Extended streaming history)을 받으면 모든 곡의 커버와 앨범명이 나와요. 최대 30일 걸려요.
   - **계정 데이터**만 있어도 쓸 수 있지만, 좋아요나 플레이리스트에 있는 곡만 커버가 나와요.
2. 메일로 받은 zip 파일을 그대로 올리거나, 압축을 풀어 json 파일을 전부 한꺼번에 올려요. 필요한 파일은 페이지가 알아서 골라 읽어요.
3. 두 종류를 다 올려도 같은 재생은 한 번만 세요.

> 휴대폰에서 카카오톡이나 인스타그램 안에서 링크를 열면 기본 브라우저(Safari, Chrome)로 열어 주세요. 앱 안의 브라우저에서는 파일 올리기와 저장이 잘 안 돼요.

## 개인정보
- 기록 파일은 내 브라우저 안에서만 읽고 저장해요. 서버로 보내지 않아요.
- 앨범 커버만 스포티파이 공개 주소(oEmbed)에서 곡 ID로 받아 와요. 로그인이나 API 키는 쓰지 않아요.
- "기록 지우기"를 누르면 브라우저에 저장된 기록이 모두 지워져요.

## 만든 방식
`index.html` 파일 하나로 돌아가는 정적 페이지예요. 서버도 빌드 과정도 없어요. GitHub Pages로 배포해요.

---

## English
A calendar of your Spotify listening history. Each day shows the album cover of the song you played most; tap a day to see everything you played, in order.

**Open → https://kdhkkrr.github.io/MuCalender/**

1. Request your data from Spotify's [privacy settings](https://www.spotify.com/account/privacy/). *Extended streaming history* gives covers and album names for every song.
2. Upload the zip you receive, or all the JSON files inside it.
3. Your files are read and stored only in your own browser. Nothing is uploaded to a server.
