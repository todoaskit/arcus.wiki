# Introduction to Open Source Software

## Basic Information
- 김동관(Dongkwan Kim)
- KAIST, School of Computing

## Summary
- [naver/arcus](https://github.com/naver/arcus)에 5월 28일에 [Pull Request](https://github.com/naver/arcus/pull/24)를 보냈고, 같은 달 29일에 Merge되었습니다.

## Pull Request
- Changed legacy \`STATEMENT\` to $(STATEMENT) in shell scripts of scripts/.
- \`STATEMENT\` 방식의 경우 몇 가지 이슈가 알려져 있어, $(STATEMENT) 방식으로 교체되었습니다. 그 이슈로는 아래와 같은 것이 있습니다.
  - Backslashes (\) inside backticks are handled in a non-obvious manner
  - Nested quoting inside $() is far more convenient.
  - It makes nesting command substitutions easier
- 교체해놓으면 나중에 유지보수를 할 때 도움이 될 것으로 예상합니다.
- 위 내용은 이 [링크](http://mywiki.wooledge.org/BashFAQ/082)를 참고했습니다.

## Trivia
- VM VirtualBox에서 boot2docker를 사용해봤습니다.
<img src="https://raw.githubusercontent.com/todoaskit/school-works/master/Introduction-to-Open-Source-Software/assets/VM_VirtualBox.png" width="600">

- macOS 환경에서 docker를 설치하고, 수정한 Arcus를 테스트해봤습니다.
<img src="https://raw.githubusercontent.com/todoaskit/school-works/master/Introduction-to-Open-Source-Software/assets/Arcus_Test.png" width="600">