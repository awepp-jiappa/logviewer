# AGENTS.md

## 프로젝트 성격
- 이 저장소는 Android Kotlin 앱 프로젝트다.
- UI 작업은 XML View 기반으로 진행한다.
- 목표 구조는 `MainActivity + DrawerLayout + LogViewerView` 다.
- 목록 UI 는 `RecyclerView` 를 사용한다.

## 작업 원칙
- 작업은 항상 단계별로 작게 진행한다.
- 각 단계가 끝날 때마다 빌드 가능한 상태를 유지한다.
- 새 기능은 현재 단계 범위만 구현한다.
- 기존 코딩 스타일을 최대한 존중한다.
- 불필요한 리팩터링은 하지 않는다.
- placeholder, TODO, 미완성 코드는 금지한다.

## 응답 원칙
- 작업 종료 시 변경 파일 목록을 항상 정리한다.
- 작업 종료 시 수동 테스트 방법을 항상 정리한다.

## 로그 뷰어 장기 목표
- `LogType`: `V`, `D`, `I`, `W`, `E`, `F`, `S`
- `DrawerLayout` 왼쪽 패널
- `RecyclerView`
- 탭 필터
- 검색
- tag 필터
- pinch zoom
- 최대 로그 개수 제한
- 오래된 로그 자동 삭제 옵션
- EventBus 연동 가능 구조
