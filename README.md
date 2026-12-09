# 대전119시민체험센터 키오스크 & ElevenLabs 녹음 도우미 패키지

## 1. 파일 구성
- `index.html` : 대전119시민체험센터 4대 안전체험 + OX 퀴즈 메인 키오스크
- `elevenlabs_helper.html` : ElevenLabs API 키로 한국어 음성 50개를 원클릭 일괄 생성·미리듣기·ZIP 다운로드하는 녹음 도우미 (GitHub에는 올리지 말고 내 PC에서만 실행)
- `audio/ko/` : 녹음 도우미에서 받은 MP3 50개를 넣는 폴더

## 2. 초간단 사용 순서
1. 내 PC에서 `elevenlabs_helper.html`을 더블클릭해 브라우저(Chrome/Edge)로 엽니다.
2. ElevenLabs API Key를 입력하고 **[목소리 불러오기]** 후 한국어 성우를 선택합니다.
3. **[🚀 미생성 전체 자동 생성 (50개)]**을 누르고, 필요한 문장만 개별 **[재녹음]**으로 다듬습니다.
4. **[📦 audio/ko 폴더째 ZIP 다운로드]**를 눌러 받은 `daejeon_119_audio_ko.zip`의 압축을 풉니다.
5. 생성된 `audio` 폴더를 `index.html`과 같은 폴더에 나란히 두고 GitHub 저장소에 함께 업로드합니다!
