# LUMINA! Ver. 0.15

## 실행 및 배포
index.html을 브라우저에서 열거나 GitHub Pages 저장소 루트에 업로드하세요. images 폴더도 함께 유지하세요. 별도 서버나 DB는 없습니다. Google Fonts는 인터넷 연결이 필요하며 BGM은 브라우저에서 합성하는 임시 음원입니다.

## 편집
index.html을 VS Code 등 텍스트 편집기로 열고 Ctrl+F로 검색하세요.
- const data : 캐릭터 기본 정보
- const rankPortraits : TOP 3 이미지 경로
- const hosts : 방송 진행자 정보
- dailyViewership : 가상 시청률
- rankPool : 랭킹 대상
- DISCIPLINARY NOTICE : 제적 공고
- DAY & NIGHT : 룰북
- CSS는 style 태그, JavaScript는 script 태그 안에 있습니다.
- lumina-triggers.md는 이전 버전에서 추출한 참고용 목록입니다. 실제 적용 데이터는 index.html에 있으며 이 문서를 편집해도 사이트에 자동 반영되지 않습니다.

## 이미지
images/eden.webp, aurum.webp, kage.webp, zahir.webp, harken.webp, taimin.webp, lilith.webp 파일을 준비하세요. 현재 실제 캐릭터 그림과 최종 음원은 제공되지 않아 포함하지 않았습니다. 로고는 HTML에 내장되어 있으며 별도 SVG도 제공합니다.

## 변경
좌상단 로고를 HOME 링크로 변경. 리더보드 해시 주소의 초기 로딩 및 해시 변경 허용 목록 누락도 수정. 기존 콘텐츠 유지.

## LIVE 영상 (v16)
`videos/soleil.mp4`, `videos/morpheus.mp4`, `videos/volkov.mp4`를 같은 이름의 최종 MP4로 교체하세요. 임시 영상은 6초, 무음, 16:9입니다. 방송 시간에만 자동 반복됩니다.


## v0.17
LIVE CHAT 옆 ! 버튼으로 채팅 이용 가이드를 열 수 있습니다. 기존 트리거 로직은 변경하지 않았습니다.

V18: 채팅 이용 가이드 텍스트 버튼 및 히든 키워드 힌트 추가.

## v22
최신 캐릭터 설정 및 공개 규정 반영. 제공된 캐릭터 PNG를 images/*.webp로 변환하여 프로필과 TOP 3에 연결. 웹 랭킹과 후원은 기존 독립 시뮬레이션이며 AI 채팅과 연동되지 않습니다.
