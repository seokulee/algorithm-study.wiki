1. Repository fork 후 개인 폴더 생성
2. 개인 폴더 내부에 매 주 새로운 폴더 생성
3. 매 주 풀기로 한 문제들 언어 상관없이 풀기!
4. 1 문제 1 커밋
5. 매 주 일요일 23:59 까지 PR
6. 월요일 (시간미정) 코드 리뷰

폴더 예시
```bash
├── personal directory 1
│   ├── w01
│   │    ├── q01.py
│   │    ├── q02.py
│   │    └── 1101.py
│   └── w02
│        ├── 예시문제.py
│        └── 1102.py
└── personal directory2
    ├── w01
    │    ├── q01.cpp
    │    ├── q02.cpp
    │    └── 1101.cpp
    └── w02
         ├── 예시문제.cpp
         └── 1102.cpp
``` 

커밋 컨벤션
```
<tag> W<00> <문제_이름>
```
| tag | description |
| :-: | :-: |
|submit|문제 제출(1문제 1제출) |
|fix|제출한 문제 수정 |
|refactor|문제 리팩토링 |
|merge| |

PR 
PR은 해당 주 일요일 23:59 까지 완료하기.
merge는 월요일 코드리뷰 후 스스로 merge. (고칠 문제 다 고친 후)
```
W<00> <id> PR
```
