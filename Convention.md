- 제안
  - feature, refactor issue를 작성하지 않는 것이 어떠한가요?
    - 이유 : 어차피 확인 안 합니다. bug issue만 작성하는 것이 어떨까요?

- issue convention
  - bug report issue convention

- pull request convention
  - 제목 : commit message와 동일하게 사용하거나 비슷한 형태로 작성
  - 최대한 작은 단위(예: code 200줄 이내)로 PR 생성 
    - 100줄 이상인 경우 중요한 부분에 미리 code review 작성
  - 한 가지 형태의 commit만 PR로
  - branch chaining 필수!
    - 두 개 이상의 직렬 작업을 PR보내려면 먼저 작업한 branch를 PR 보내기
    - 먼저 작업한 branch에서 새로운 branch를 만들어 작업하여 Push하기
    - 두 번째 PR을 보낼 때 base를 먼저 작업한 branch로 변경하여 PR 보내기
      - 이유: branch chaining으로 code review에서 해당 PR의 코드만 확인하여 편의성 증대

- git strategy
  - remote
    - project repository를 origin으로 사용
  - branch
    - main : 오로지 merge만 되는 branch
    - release : Xcode Cloud와 연동되어 Test Flight에 자동으로 올려주는 branch

- branch convention
  - branch 이름은 commit message 접두어와 개발하려고 하는 내용을 /로 구분
  - 예시 : feat/calendar

- commit message convention
  - 기능 개발 예시 -> feat: calendar scene UI
  - 버그 해결 예시 -> bug: timer scene memory crash #1
    - 버그의 해결방법이나 해결 후 상태가 아닌, 버그 해결 전의 상태를 적습니다.
    - 메시지의 끝에 이슈번호를 기입합니다.
  - 접두어
    - feat : 기능 개발
    - bug : 버그 해결
    - refactor : 리펙토링
    - docs : README 수정 등
    - style : 폴더링, 위치 이동 등

- merge convention
  - rebase then merge 방식
    - 이유 : git log를 단순화하고, 하나의 PR 단위를 명확하게 확인하기 위함
  - 방법 (branch 이름이 feat/calendar인 경우)
    - git switch main
    - git pull origin main
    - git switch feature/calendar
    - git rebase main
      - rebase conflict 확인시 해결
        - Xcode를 열어서 conflict 해결 후 git add ., git rebase --continue 입력
          - commit message 수정 혹은 유지
        - 되돌리고 싶으면 git rebase --abort 입력
        - **반드시 build, run 확인!**
    - git push -f origin feature/calendar 입력
    - Github에서 merge 후 branch 삭제
