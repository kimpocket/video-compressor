# 🎬 영상 용량 압축기

FFmpeg 기반 영상 비트레이트 압축 도구 (Windows 배치파일)

## 사용 방법

### 1단계 — ffmpeg.exe 준비
1. [https://ffmpeg.org/download.html](https://ffmpeg.org/download.html) 접속
2. **Windows** → **Windows builds by BtbN** 클릭
3. `ffmpeg-master-latest-win64-gpl.zip` 다운로드
4. 압축 해제 후 `bin` 폴더 안의 `ffmpeg.exe` 꺼내기

### 2단계 — 파일 배치
```
📁 아무 폴더
  ├── 영상압축기.bat   ← 이 파일
  └── ffmpeg.exe       ← 위에서 꺼낸 파일
```

### 3단계 — 실행
1. `영상압축기.bat` 더블클릭
2. 파일 선택 창에서 압축할 영상 선택
3. 비트레이트 선택 (600k / 1000k / 직접 입력)
4. Y 입력 → 압축 시작
5. 완료되면 자동으로 저장 폴더 열림

## 출력 파일
원본과 같은 폴더에 저장됩니다.
```
원본: lecture.mp4
출력: lecture_600k.mp4
```

## 지원 형식
MP4, MOV, AVI, MKV, WEBM

## 요구 사항
- Windows 10 / 11
- ffmpeg.exe (설치 불필요, 파일만 있으면 됨)
