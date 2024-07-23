# 👑 Branch

```bash
main
	ㄴdeploy
		ㄴdevelop			
				ㄴfeature/깃헙이슈번호/작업내역
```

브랜치 예시)

```jsx
feature/WDR-31-FE/weddingHallMain
feature/WDR-7-FE/mainPage
feature/WDR-78-FE/pagination
feature/WDR-79-FE/searchReviewModal
feature/WDR-85-FE/adminMain
feature/WDR-86-FE/customerList
feature/WDR-98-FE/customerDetail
```

# 👑 [Commit Rule](https://www.notion.so/40a794a27f774e1cbe98596b56e9134f?pvs=21)

[Commit Rule](https://www.notion.so/40a794a27f774e1cbe98596b56e9134f?pvs=21)

# Git Commit Convention

- feat : [FE / BE] 작업내역
    - : 기준 양 옆 스페이스

```jsx
feat : [FE] 공통 footer 1차 완성

```

# Git PR Convention

- PR 템플릿 형식 지켜서 날리기
- PR 명 : [PR] FE / BE - 작업내역
    
    ```jsx
    [PR] FE - 스탠다드 카테고리 필터링 기능 완성 
    
    [PR] BE - 프론트 공통 템플릿 세팅 & 분리 
    ```
    

# Github Issue  Convention

[feat]  작업내역

[fix]  작업내역

[chore]  작업내역 

**Commit Rule 참고하기**

# Github Issue  작성 내용 템플릿

```bash
## 💁 설명
- 글쓰기 페이지 세부기능 명세

## 📑 체크리스트

- [x]  뒤로가기 버튼 구현 - 메인 페이지 이동
- [ ] 작성자 edit block 상태로
- [x] 글쓰기 폼 작성
  -  이미지 - 여러장 가능(여러장일 경우 대표사진은 첫번째 사진)
  - 시간대 - date, time picker
  - 위치 - 지도api
- [x] 작성 완료 버튼 구현

## 🚧 주의 사항

- 작성완료 버튼을 누르기 전에 다른 페이지로 이동 시 모든 데이터 삭제
- 갤러리 접근 권한 필요
```

### 깃 허브 명령어

```bash
## 💁 명령어 설명
git init 저장소 초기화 

git add 내가 저장한 파일을 로컬에서 추가할때 사용합니다.
git add . 내가 가지고 있는 모든 파일을 의미합니다.

git commit 내가 add한 파일을 로컬에 저장할 때 사용합니다.
git commit -m "" 내가 commit 할 때 보낼 메시지를 말합니다.

git branch -a 브랜치를 확인 
git branch -m main 브랜치 명을 main으로 변경
git branch 브랜치명 새로운 브랜치를 만들 때 사용합니다.

git switch 브랜치명 브랜치를 변경합니다.
git checkout -b 브랜치명 origin/브랜치명
-> 원격에 있는 브랜치를 로컬에서 사용하고자 받을 때 사용합니다.

git clone 원격 저장소를 내 로컬 저장소와 연결해 줍니다.

git fetch Origin 브랜치명  원격 저장소의 변경사항을 가져오기 
git fetch --prune 원격 저장소에서 더 이상 존재하지 않는 원격 브랜치들을 제거합니다.

git push --set-upstream 원격저장소에 정보를 넣거나 명령을 넣을 때 사용합니다.
git pull 원격저장소에서 로컬 저장소로 정보를 받을 때 사용합니다.

## 지켜야 할 규칙
- 절대 100MB이상의 용량을 가진 파일을 넣어선 안됩니다.
-> 해결책
만약 커밋을 했을 경우 push할 때 에러가 나며,
이러한 경우 이전 커밋까지 제거합니다.
-> 조건 : 첫 커밋이었을 경우 이전 커밋이 제거 되지 않으므로 git init으로 초기화를 시켜야 합니다.
## 백업하는 방법
1. 원격에 있는 브랜치를 먼저 삭제하지 말것
2. 로컬에 아직 파일이 남아있다면 그 파일을 마우스 우측 키를 눌러 파일탐색기를 연 후 
복사해 둘 것
3. git fetch origin 해서 패치 확인 할 것
4. git pull을 받아 원격내용을 먼저 받을 것
5. 파일 내에 있는 내용을 제거후 push하여 그 폴더를 비울 것
6. 폴더를 비운 후 백업한 파일을 넣은 후 add. commit 후 푸쉬할것
7. 그 후 풀리퀘스트를 하여 origin/develop에 반영할 것
```