## Branch Naming Convention (examples)
- feat/add-new-feature
- chore

## Commit Process
1. local master와 origin master 동기화 `git checkout master && git pull origin master`
2. master 기준으로 브랜치 생성 `git checkout -b [branch_name] master`
3. branch에서 개발
4. 최신 master 내려받기 `git checkout master && git pull origin master`
5. 개발 브랜치로 전환 후 master에 rebase `git checkout [branch_name] && git rebase master`
6. 충돌 파일 적절히 변경 후 **저장** `git add .`
7. rebase 진행 `git rebase --continue`
8. master에서 개발 브랜치 병합 `git checkout master && git merge [branch_name]`
9. remote도 변경 `git push origin master`

## Commit Message Convention
[Udacity Style Guide](https://udacity.github.io/git-styleguide/)

한국어 설명: https://webruden.tistory.com/486

