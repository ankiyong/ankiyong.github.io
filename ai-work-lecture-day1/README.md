# AI와 함께하는 업무: 1일차 강의안

기획예산처 AI 활용 특강 1일차 자료입니다. 업무 문제 찾기부터 정책보고서와 인포그래픽 제작까지를 모듈 10개의 실습으로 진행합니다.

| 판 | 수강생 페이지 | 강사 슬라이드쇼 |
| --- | --- | --- |
| 기본 | https://ankiyong.github.io/ai-work-lecture-day1/ | https://ankiyong.github.io/ai-work-lecture-day1/instructor/ |
| 개정안 v2 | https://ankiyong.github.io/ai-work-lecture-day1/v2/ | https://ankiyong.github.io/ai-work-lecture-day1/v2/instructor/ |
| 실습 개정안 v3 | https://ankiyong.github.io/ai-work-lecture-day1/v3/ | https://ankiyong.github.io/ai-work-lecture-day1/v3/instructor/ |

- v2: 보고서 흐름을 기획 3단계 → 작성 5단계 → 최종 검토로 바꾼 판. 예시 주제는 민원 신청서 보완요청 줄이기(가상)입니다.
- v3: 작업을 하나씩 나눈 프롬프트 ①~⑳으로 실습을 다시 짠 판

입력한 내용은 쓰는 브라우저에만 저장되고, 판마다 따로 저장됩니다.

## 모듈

시작하기 → 01 AI가 바꿔놓은 세상 → 02 마크다운 기초 → 03 정책보고서 주제 정하기 → 04 작업별 AI 선택 → 05 Gemini로 자료 조사 → 06 GPT와 보고서 기획 → 07 보고서 작성 방법 → 08 기획안과 양식으로 보고서 작성 → 09 Gemini Notebook → 10 보고서 요약·인포그래픽

## 폴더 구성

- `index.html`, `instructor/`: 기본판 수강생 페이지와 강사 슬라이드쇼
- `v2/`, `v3/`: 개정안. 각각 `instructor/`가 들어 있습니다.
- `assets/forms/`: 실습용 보고서 양식(`form1.hwpx`, `form2.hwp`)
- `assets/skills/hwpx-writer/`: 수업에서 쓰는 hwpx-writer 스킬
- `assets/video/`, `assets/*.png`, `assets/*.webp`: 장표에 쓰는 영상과 이미지
- `robots.txt`: 검색 수집 차단 설정(`Disallow: /`). 사이트 최상위가 아닌 폴더 안에 있어서 검색 엔진이 읽지 않습니다.

## 강사 슬라이드쇼 조작

| 키 | 동작 |
| --- | --- |
| 왼쪽 클릭 · → · Space · PageDown | 다음 (단계가 있는 장은 다음 단계) |
| 오른쪽 클릭 · ← · PageUp | 이전 |
| F | 전체 화면 |
| O | 전체 보기, Esc로 닫기 |
| Home · End | 처음 · 끝 |

주소 끝에 `#23`처럼 붙이면 그 장이 바로 열립니다.

## 내용 수정

이 폴더의 HTML은 빌드 결과물이라 직접 고치지 않습니다. 원본은 기존 저장소 `ankiyong/ai-work-lecture-day1`의 `src/`에 있고, 거기서 `python src/build.py`로 다시 만든 `docs/` 내용을 이 폴더에 덮어씁니다.
