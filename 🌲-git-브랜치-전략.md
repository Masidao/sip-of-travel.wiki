## Gitlab Flow
- main 브랜치 
- develop 브랜치
  - 기능에 대한 개발이 완료 후 머지.
- feature 브랜치
  - 기능을 개발하는 브랜치.
  - 브랜치명은 이슈 넘버로. ex) feature/#1
  - 생성된 이슈에서 브랜치 생성
  <img width="500" alt="스크린샷 2024-09-20 오후 3 44 22" src="https://github.com/user-attachments/assets/5012beb3-50b4-468d-8b7c-df1a72dac1d1">
- production 브랜치
  - 실제 배포가 일어나는 브랜치.

### 위크플로우 
1. 개발자들은 develop 브랜치에서 feature 브랜치를 만들어 작업합니다.
2. 기능 개발이 완료되면 develop 브랜치로 머지합니다.
3. develop 브랜치의 변경사항이 충분히 안정화되면 main 브랜치로 머지합니다.
4. main의 변경사항은 production 브랜치로 머지되어 배포됩니다.

```mermaid
gitGraph
    commit
    branch develop
    checkout develop
    commit
    commit
    branch feature/1
    checkout feature/1
    commit
    commit
    checkout develop
    merge feature/1
    checkout main
    merge develop
    branch production
    checkout production
    commit
    checkout develop
    branch feature/2
    checkout feature/2
    commit
    commit
    checkout develop
    merge feature/2
    checkout main
    merge develop
    checkout production
    merge main
```
