
# 도입 이유
* 컨벤션을 지키는 것은 프로젝트 관리와 협업에 있어서 중요한 부분
* 서로의 작업을 이해하고 효율적이고 안정적으로 관리하도록 함

## type: Subject 형식

> 변경 사항에 대해 간결하고 요점있게 적기 <br>
> **개조식으로** 작성하기(50자 이내) <br>
> type:(space)Subject로, : 뒤에만 space를 넣음 <br>
> 영어로 작성한다면 대문자 시작이 일반적이나, 편의를 위해 한글 작성 권장 <br>
> 마지막에 특수문자는 삽입하지 않음 예) 마침표(.), 느낌표(!), 물음표(?) <br>

### type

    * feat: 새로운 기능 추가
    * fix: 버그 수정
    * design: CSS 등 사용자 UI 디자인 변경
    * !BREAKING CHANGE: 커다란 API 변경
    * !HOTFIX: 급하게 치명적인 버그 수정
    * style: 코드 포맷, 세미 콜론 누락 등의 변경으로 코드 의미에 영향주지 않음
    * refactor: 프로덕션 코드 리팩토링
    * comment: 필요한 주석 추가 및 변경
    * docs: 문서 수정
    * test: 테스트 코드, 리팩토링 테스트 코드 추가
    * chore: 빌드 부분 혹은 패키지 매니저 수정사항
    * rename: 파일 혹은 폴더명을 수정하거나 옮기는 작업만 수행
    * remove: 파일, 폴더 삭제하는 작업만 수행

### Subject-한글 참고

    * Add: 추가
    * Remove: 삭제
    * Simplify: 단순화
    * Update: 보완
    * Implement: 구현
    * Prevent: 방지
    * Move: 이동
    * Rename: 이름 변경


<details>
<summary> 예시) </summary>
<div markdown="1">
 1. feat<br>
 * feat: 로그인 기능 구현 <br>
 * feat: 상품 검색 기능 추가 <br>
 * feat: 이메일 알림 기능 개발 <br>
 * feat: 실시간 채팅 기능 구현 <br>
 * feat: 파일 업로드 기능 추가 <br>
 2. fix <br>
 * fix: 로그인 시간 초과 오류 수정 <br>
 * fix: 상품 이미지 로딩 문제 해결 <br>
 * fix: 주문 취소 버튼 클릭 안 되는 버그 수정 <br>
 * fix: 결제 오류 수정 <br>
 * fix: 장바구니 갱신 오류 수정 <br>
 3. design <br>
 * design: 메인 페이지 레이아웃 변경 <br>
 * design: 상품 목록 카드 디자인 업데이트 <br>
 * design: 새로운 로고 및 아이콘 추가 <br>
 * design: 모바일 뷰포트 디자인 수정 <br>
 * design: 버튼 스타일 변경 <br>
 4. refactor <br>
 * refactor: 상품 상세 페이지 코드 정리 <br>
 * refactor: 로그인 인증 로직 개선 <br>
 * refactor: 장바구니 관련 코드 리팩토링 <br>
 * refactor: 주문 처리 로직 개선 <br>
 * refactor: API 요청 코드 리팩토링 <br>
 5. docs <br>
 * docs: 회원가입 안내 문서 업데이트 <br>
 * docs: API 문서 보강 <br>
 * docs: 사용자 매뉴얼 업데이트 <br>
 * docs: 프로젝트 README.md 수정 <br>
 * docs: 개발 가이드 문서 작성 <br>
 6.!BREAKING CHANGE <br>
 * !BREAKING CHANGE: 사용자 모델 구조 변경 <br>
 * !BREAKING CHANGE: API 응답 형식 변경 <br>
 * !BREAKING CHANGE: 기존 함수 시그니처 변경 <br>
 * !BREAKING CHANGE: 데이터베이스 스키마 수정 <br>
 * !BREAKING CHANGE: 라이브러리 버전 업데이트 <br>
 7. !HOTFIX <br>
 * !HOTFIX: 로그인 시스템 보안 취약점 수정 <br>
 * !HOTFIX: 상품 주문 오류 긴급 수정 <br>
 * !HOTFIX: 잘못된 요청으로 인한 데이터 손실 수정 <br>
 * !HOTFIX: 서비스 다운 이슈 빠른 대응 <br>
 * !HOTFIX: 보안 강화를 위한 취약점 수정 <br>
 8. comment <br>
 * comment: 로그인 함수에 주석 추가 <br>
 * comment: 코드 리뷰 후 주석 수정 <br>
 * comment: 사용자 입력 폼에 설명 주석 추가 <br>
 * comment: 복잡한 로직에 대한 설명 주석 추가 <br>
 * comment: 임시 디버깅용 주석 추가 <br>
 9. test <br>
 * test: 상품 검색 기능에 대한 유닛 테스트 추가<br> 
 * test: 사용자 인증 로직에 대한 테스트 케이스 작성<br> `
 * test: API 응답 데이터 검증을 위한 테스트 추가 <br>
 * test: UI 컴포넌트에 대한 테스트 코드 작성 <br>
 * test: 리팩토링 후 기능 동작 여부 확인하는 테스트 케이스 추가 <br>
 10. chore <br>
 * chore: Webpack 설정 업데이트 <br>
 * chore: 프로젝트 의존성 라이브러리 업그레이드 <br>
 * chore: 빌드 스크립트 수정 <br>
 * chore: 배포 자동화 스크립트 변경 <br>
 * chore: 프로젝트 폴더 구조 변경 <br>
 11. rename <br>
 * rename: 컴포넌트 파일명 변경 <br>
 * rename: 이미지 폴더명 수정 <br>
 * rename: 라우터 경로명 변경 <br>
 * rename: 스타일 시트 파일명 변경 <br>
 * rename: 서비스 모듈 파일명 수정 <br>
 12. remove <br>
 * remove: 더 이상 사용되지 않는 컴포넌트 파일 삭제 <br>
 * remove: 불필요한 이미지 파일 제거 <br>
 * remove: 사용되지 않는 라이브러리 폴더 삭제 <br>
 * remove: 임시로 생성된 파일 삭제 <br>
 * remove: 불필요한 문서 파일 제거 <br>
</div>
</details>

## 주요 명령어
### 버전 관리 관련
1. git add . <br>
  commit의 전 단계 <br>
  로컬 디렉토리의 전체 변경 내용을 staging 영역으로 추가 <br>
  
2. git commit -m "커밋메세지" <br>
  실제로 저장하는 명령어 <br>

3. git pull <br>
  원격 저장소에 있는 데이터를 받아오는 명령어 <br>

4. git push origin main <br>
  로컬 브랜치의 commit  파일을 원격 저장소로 보내는 명령어 <br>

### branch 관련(더욱 안전한 버전 관리 시-권장 사항)

1. git branch 브랜치명 <br>
	브랜치 생성 <br>
	원본 파일 변경하지 않고, 새 브랜치에 따로 작업하고 싶을 때 <br>

2. git checkout 브랜치명 <br>
	브랜치 이동 <br>
	
	git checkout -b 브랜치명 <br>
	-> 1+2 위 두 개를 합친 것으로, 브랜치 생성 후 바로 생성된 브랜치로 이동 <br>

3. git merge 브랜치명 <br>
	(develop 브랜치로 이동: git checkout develop) <br>
	새브랜치에서 작업한 후 병합할 때 <br>

4. git branch -d 브랜치명 <br>
	브랜치 삭제 <br>
	
> **작업순서**
> 1. 새 브랜치에서 작업 후, git commit(현 위치: 새 브랜치)
> 2. develop으로 이동하여 pull(현 위치: develop) -> git checkout develop
> 3. merge하기(현 위치: develop) -> git merge 새브랜치명
> 4. push하기(현 위치: develop) -> git push origin develop

### 기타
- git branch <br>
모든 로컬 브랜치 조회 <br>

- git branch -r <br>
모든 원격 브랜치 조회 <br>

- git status <br>
로컬 브랜치에서 작업 디렉토리와 스테이징 영역의 현재 파일 상태 확인 <br>

- git log <br>
git 커밋 히스토리 확인 <br>

- touch .gitignore <br>
새로운 .gitignore 파일을 생성 <br>
