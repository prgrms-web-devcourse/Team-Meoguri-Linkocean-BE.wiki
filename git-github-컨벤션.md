### GitHub 공유 방식

원격 레포 로컬에 클론해서 작업하기.   [prgrms-be-devcourse](https://github.com/prgrms-be-devcourse)

### 브랜치 관련

---

- GItFlow
    - `main`
        - 배포용 브랜치, 항상 동작해야 한다.
        
    - `develop`
        - 개발용 브랜치, 기능 개발이 끝난 feature 브랜치에 병합된다. 항상 동작해야 한다.
        
- PR 을 통해 dev 에 반영 되는 브랜치
    - `feature/AIR-100`
        - 기능 개발 브랜치
        - dev 로 부터 따온다.
        
    - `refactor/AIR-100`
        - 대규모 리팩토링 용 브랜치
        
- PR 을 통해 dev와 main 에 반영 되는 브랜치
    - `hotfix/AIR-100`

---

- Branch Protections
    - GitHub Actions 브랜치 merge, push, pr 마다 제약조건을 설정해 안전하게 유지하기
        - checkstyle - (naver code convention 맞지 않으면 빌드 실패 → GitHub Actions 실패 →해당 pr merge 불가능)
        - jacoco - (test converage 0.8 넘지 않으면 빌드 실패 → GitHub Actions 실패 → 해당 pr merge 불가능)

<p align="center">
<img src="https://user-images.githubusercontent.com/67302707/184497901-b45cf189-d173-40fb-9c1f-b775cb0e01d0.png" alt="drawing" width="200"/>
</p>

---

- 깃 컨벤션 (더 자세히 정하기)
    - `feat: commit message`
    - [https://gist.github.com/hyuk0309/dea61cf45bc99d9748cd7ee6b0230185](https://gist.github.com/hyuk0309/dea61cf45bc99d9748cd7ee6b0230185)

- PR, Code Review
    - Reviewer 수 - `2명, approved`
    - 리뷰어 선정
        - 이슈 번호 % 4 → id
            - id(0) → 하하, 하니
            - id(1) → 하니, 제이콥
            - id(2) → 제이콥, 크러쉬
            - id(3) → 크러쉬, 하하
        - 겹치는 경우 아래 화살표를 따라 한명 추가
            - 하하 → 하니
            - 하니 → 제이콥
            - 제이콥 → 크러쉬
            - 크러쉬 → 하니
    - Code Review 언제까지 완료할지 - `12h`
    - PR 템플릿
    
    ```
    <!-- PR 제목 양식 예시: [LO-N] 회원 기능 도메인 -->
    
    ## 🛠️ 작업 내용
    -
    
    ## 🗨️ 기타
    <!-- PR 포인트 혹은 궁금한 점 등등 적어주시면 됩니다. 없으시면 지워주세요 -->
    - 
    
    ## 😎 리뷰어
    <!-- 리뷰어를 지정했으면 지워주세요 -->
    - 리뷰어 선정
        - 이슈 번호 % 4 → id
            - id(0) → 하하, 하니
            - id(1) → 하니, 제이콥
            - id(2) → 제이콥, 크러쉬
            - id(3) → 크러쉬, 하하
        - 겹치는 경우 아래 화살표를 따라 한명 추가
            - 하하 → 하니
            - 하니 → 제이콥
            - 제이콥 → 크러쉬
            - 크러쉬 → 하니
    ```