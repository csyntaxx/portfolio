# 최서연 UX/UI 포트폴리오 웹사이트

## 구조
- index.html 하나에 HTML/CSS/JS. 빌드 도구 없음.
- assets/ : 이미지, riso 종이 텍스처(paper.jpg), Poppins woff2

## 디자인 기준
- Figma: https://www.figma.com/design/Ur9hh9sKInKRcjLVWzGYxC/?node-id=128-2
- 색: ink #160E33, muted #6B667D, primary #412298, card #EAE5F7, line #E6E2F1, dark #140A3D
- 타입(Poppins): Display L300 72/120, H1 L300 64/125, Lead L300 28/150, H3 M500 22/150,
  BodyL 20/150, Body 16/160, Label 13/150, SectionLabel M500 18/150
- Beyond 헤드라인: M500 96/140

## 유지할 인터랙션
- 히어로: 풀스크린 일러스트 -> 스크롤하면 라운드 카드로 축소, 문구 등장
- Beyond: 별이 오른쪽 -> 왼쪽 이동, 빛줄기가 펼쳐진 만큼 헤드라인 노출
- 상단 고정 헤더(풀스크린 위에서는 흰 글씨)
- prefers-reduced-motion 대응

## TODO
- VUEW / ORIV 카드의 설명과 태그가 맞지 않음
- 이메일 2종(@email.com, @gmail.com) 통일
- Behance / LinkedIn / Instagram 링크 없음
- Toolkit 빈 카드 3개, 프로젝트 상세 페이지 없음
- GitHub(ch0i3/portfolio) 커밋 및 GitHub Pages 배포 미완료
- 문구를 지어내지 말 것
