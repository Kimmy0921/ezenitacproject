"# ezenitacproject" 
"# ezenitproject" 
"# ezenitacproject" 
"# ezenitacproject" 


### 내 컴퓨터의 git 저장소로 github 저장소를 초기화

- 작업 폴터를 git 저장소로 초기화
    ```shell
    git init
    ```

- 작업 폴더에 `.git` 폴더가 생성되었는지 확인

- 파일 추가
    ```shell
    git add 01.md
    ```

- 상태 확인하기
    ```shell
    git status
    ```

- 커밋 하기
    ```shell
    git commit -m 'first commit'
    ```


- 깃 저장 주소 삭제
    ```shell
    git remote remove origin
    ```


- github에 새로운 저장소를 생성하면서 / 내 pc의 git 저장소를 연결하기
    ```shell
echo "# ezenitacproject" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/Kimmy0921/ezenitacproject.git
git push -u origin main
    ```
    - 주소 부분에 자신의 github 저장소 주소를 넣어야 함

