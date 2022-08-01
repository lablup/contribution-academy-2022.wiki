# Backend.AI 프로젝트에서 git config 확인 및 설정
**_이 설정은 필수가 아닙니다._** 컨트리뷰션 아카데미 멘티분들이 기여하신 기록이 보기 쉽게 남도록 하기 위함입니다.

Backend.AI 디렉토리에서 `git config -l` 명령어로 username과 email이 설정되어있는지 확인합니다.
`--local` 옵션과 `--global` 옵션을 추가하여 로컬 설정, 글로벌 설정을 나눠서 확인할 수 있습니다.

- Enter command
<img width="499" alt="image" src="https://user-images.githubusercontent.com/44239739/182076190-c020ece6-b378-4963-b12c-df64d6e28623.png">

- Check listed configs
<img width="346" alt="스크린샷 2022-08-01 오후 2 14 58" src="https://user-images.githubusercontent.com/44239739/182077053-b8f39c0f-98b7-40bf-8277-220569096d64.png">

만약 username과 email이 없다면
- `git config --local user.name "My Name"`
- `git config --local user.email myemail@example.com`

위 커맨드로 설정하실 수 있습니다.
`git config`에 대해 좀 더 자세히 보고싶으시면 [git-scm.com](https://git-scm.com/book/ko/v2/시작하기-Git-최초-설정)을 확인하시면 됩니다.


# 기여하기
1. `git fetch`로 원격 저장소의 branch를 업데이트합니다.
2. `git swtich docs/2022-ossca-translation-base`로 한국어 번역 branch로 switch 합니다.
3. docs/2022-ossca-translation-base branch에서 새로운 branch를 생성합니다.

- `git swtich -c docs/<my-branch-name>`

4. docs/locales/ko/LC_MESSAGES/ 경로 아래에 있는 .po 파일들 중 하나 혹은 다수의 파일에 한국어 번역을 추가합니다. 번역 결과는 [직접 빌드](#빌드)하여 확인할 수 있습니다.
- Before
<img width="614" alt="스크린샷 2022-08-01 오후 2 37 11" src="https://user-images.githubusercontent.com/44239739/182079367-0740b98f-c6e4-4d14-b4e9-a9d7a914170b.png">

- After
<img width="613" alt="스크린샷 2022-08-01 오후 2 37 28" src="https://user-images.githubusercontent.com/44239739/182079407-d6f74828-841b-470e-bd4e-0904eecee320.png">

5. 파일을 저장하고, commit까지 작성합니다. commit 메시지는 [블로그](https://blog.lablup.com/posts/2021/07/05/backendai-contribution-guide/#pull-request-작성-요령)에서 나와있는대로, [conventional commit 스타일](https://www.conventionalcommits.org/en/v1.0.0/)을 따릅니다. 이 branch의 commit은 모두 한국어 번역이므로 어떤 파일을 번역했는지 간략하게 추가해주셔도 좋습니다.
6. commit을 작성한 뒤 push 합니다.
7. https://github.com/lablup/backend.ai/pulls 에서 PR을 작성합니다.

- 🚨반드시 **docs**, **skip:changelog**, **skip:ci** label을 추가해주세요!
- https://github.com/lablup/backend.ai/pull/618 을 참고하실 수 있습니다.

## 주의!!
- `force push`를 하면 안됩니다.
- 하나의 branch에서 많은 branch가 생성되므로, `git pull`혹은 `git fetch`, `git merge`를 수시로 해줘서 local branch를 항상 최신화하는 것이 좋습니다.

## 빌드
- https://github.com/lablup/backend.ai/blob/main/docs/README.md 이 문서를 참고하여 수정된 파일을 바탕으로 직접 html을 빌드하여 미리 번역 결과를 확인해보실 수 있습니다.

이와 같은 기여가 어떻게 번역된 문서로 바뀌는지 기술적으로 궁금하신 분들은 [translation-shpinx 문서](https://docs.readthedocs.io/en/stable/guides/manage-translations-sphinx.html)를 참고하시면 됩니다.
