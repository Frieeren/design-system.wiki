## 아이디어
- 어떤 기능?
  - 핵심 컴포넌트 지원
  - 디자인 시스템 기능
    - 일관된 Foundation 지원(색상/타이포그래피/간격)
    - 다크모드 지원
    - 접근성(a11y) 지원
- 기존 솔루션 비교
  - UI Kit(Ant Design, Material-UI (MUI))
    - ✅ 커뮤니티
    - ✅ 풍부한 컴포넌트(안정성 검증)
    - ❌ 무거운 번들
    - ❌ Ant Design 스타일이나 Material Design에 종속(커스터마이징 한계)
  - Copy-Paste 방식(Shadcn)
    - ✅ 가벼운 번들
    - ✅ 커스터마이징
    - ❌ 상대적으로 적은 컴포넌트 수
    - ❌ 컴포넌트 업데이트 시 수동으로 코드 교체
  - **자체 디자인 시스템 컴포넌트의 차별점**
    - ✅ 가벼운 번들
    - ✅ 커스터마이징
    - ✅ token -> component -> code gen 워크플로우에 맞춤
    - ❌ 높은 초기 개발 비용
    - ❌ 초기 커뮤니티

> "token → component → code gen 워크플로우"는 자체 시스템에서만 완벽 구현 가능하고 외부 라이브러리 의존성에서 자유로워지기 때문에 자체 디자인시스템을 만들어보고자 합니다.

<br />

## 라이선스 선택
- 순수 오픈소스이기 때문에 MIT

<br />

## 지원 환경
- Node 지원범위(v22)
  - 2024년 10월 LTS 진입, 2027년까지 장기 지원
- 브라우저 지원범위
  - `> last 2 versions, not dead, > 0.2%` (default)
  - `chrome >= 64, safari >= 11.1, firefox >= 62, edge >= 79, opera >= 51` (import.meta)
- 어떤 환경에서 동작?(브라우저, Node)

<br />

## 개발 환경 및 프로젝트 구조
- 언어: typescript
- 패키지 관리: pnpm
- 번들러: rollup
- 트랜스 파일러: babel
- 문서화: storybook
- 테스트: storybook + jest + @testing-library/react
- 스타일링: scss
- 에디터 설정: .vscode/*.json
- 모듈 시스템: esm

<br />

## 의존성 관리
- peerDependencies: 사용자가 관리
  - react
  - react-dom
- dependencies: 패키지 작동에 필요한 라이브러리
- devDependencies: 개발 도구

<br />

## CI/CD 설정
- CI 구축(테스트, 린트, 타입체크)
- CD 구축(pre-release, release, Storybook)

<br />

## 참고
- https://tech.kakao.com/posts/611
- https://www.youtube.com/watch?v=I5777LqYDP8
- https://8percent.github.io/2024-07-15/frontend-eds-improvement/
- https://tech.socarcorp.kr/design/2020/06/23/socar-design-system-01.html
- https://toss.im/slash-21/sessions/3-4
- https://github.com/daangn/seed-design
- https://github.com/channel-io/bezier-react
- https://m.blog.naver.com/naverfinancial/223222195784
- https://m3.material.io/