
# GitHub-Flow


![gitHub-Flow](https://github.com/keemnayn/withbooks-project/assets/132437692/f6d29ad6-b7a9-4f2f-8b4b-61a40dda4006)

**우리 Withbooks 가 사용하는 Git 전략입니다** <br>
여기서 팀원 여러분은 MAIN을 develop 으로 치환해서 생각하시면 됩니다.
- main은 주기적으로 git 관리자가 develop→main으로 pull request 하여 버전을 유지
- main을 보호하기 위해 develop 브랜치를 만듦

## main

* 기준이 되는 브랜치
* 안정적이고 테스트가 완료된 버전의 코드가 반영되는 **배포 가능** 브랜치

## develop

* 개발 브랜치
* 팀의 **개발이 진행되는 현장**이자, up-to-date 파일이 있는 곳
* 개발자들이 이 브랜치를 기준으로 각자 작업한 기능들을 Merge

## feature(각자)
 * source를 원격 develop으로 가져와 각자 기능별로 local에서 사용하는 브랜치


## 참고 사항
### git branch 전략에 Git-Flow와 GitHub-Flow 가 있는데, Git-Hub를 선택한 이유?
- 소규모 팀에 적절함
- 배포에 용이함
- 빠른 속도와 안정적인 운영을 동시에 가져갈 수 있음
- Feature 브랜치의 수명을 짧게 가져 가면 conflict 위험성도 줄일 수 있음
저희는 안정성 측면을 살피기 위해 두 전략이 합쳐졌다고 이해하시면 됩니다.

## 읽어보면 도움되는 IT 서비스 회사의 Git 관련 문서
<당근 테크 블로그> <br>
https://medium.com/daangn/%EB%A7%A4%EC%9D%BC-%EB%B0%B0%ED%8F%AC%ED%95%98%EB%8A%94-%ED%8C%80%EC%9D%B4-%EB%90%98%EB%8A%94-%EC%97%AC%EC%A0%95-1-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5-%EA%B0%9C%EC%84%A0%ED%95%98%EA%B8%B0-1a1df85b2cff

<우아한 기술 블로그> <br>
https://techblog.woowahan.com/2553/