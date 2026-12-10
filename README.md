# ax-j2a-test-repo

J2A(Jenkins → GitHub Actions 전환 Agent)가 만든 PR을 받는 테스트 저장소입니다.

- `Jenkinsfile`: 변환 입력 예시 (Build·Test 두 단계)
- `Makefile`: Jenkinsfile이 호출하는 `make build`, `make test` 대상
- J2A는 `j2a/<name>-<요청ID 앞 8자>` 브랜치에 `.github/workflows/<name>.yml`을 커밋하고 PR을 엽니다. merge는 사람이 합니다.
