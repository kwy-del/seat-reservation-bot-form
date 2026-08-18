# seat-reservation-bot-form

[seat-reservation-bot](https://github.com/kwy-del/seat-reservation-bot)의 예약
요일/후보 좌석을 모바일에서도 편하게 바꾸기 위한 정적 입력 폼.

백엔드는 없다. 이 폼은 아무 데이터도 저장하지 않으며, 제출 시 값이 미리 채워진
GitHub Issue 작성 화면(`seat-reservation-bot`의 "좌석예약 스케줄 변경" 템플릿)으로
이동시켜줄 뿐이다. 실제 반영은 그 저장소의 `update-schedule.yml` 워크플로우가
처리한다. 이슈 제출 자체는 `seat-reservation-bot`이 비공개 저장소이므로 GitHub
로그인 + 해당 저장소 접근 권한이 있어야 가능하다.

이 저장소는 GitHub Pages를 위해 public이어야 하지만, 담긴 내용은 입력 폼
HTML/CSS/JS와 아이콘뿐이라 사내 정보나 자격증명은 없다.
