# Git 공부
[참고](https://m.blog.naver.com/PostView.naver?blogId=codeitofficial&logNo=221946628621&proxyReferer=https:%2F%2Fm.search.naver.com%2Fsearch.naver%3Fsm%3Dmtb_hty.top%26where%3Dm%26oquery%3D%25EC%25BD%2594%25EB%2593%259C%25EC%259E%2587%2Bgit%2Bpush%2B-u%2Borigin%2Bmaster%26tqi%3Dhjtvlwprv2hsstJ3DOZssssst4G-443840%26query%3D%25EC%25BD%2594%25EB%2593%259C%25EC%259E%2587%2Bgit%2Bpush%2Borigin%2Bmaster)

### 1. init
```
git init

git config user.name ' '
git config user.email ' '
```

### 2-1. clone
``` git clone <리포지터리 url> <디렉터리>```

### 2-2. remote add
``` git remote add <리포지터리 이름>(내가 원하는 대로, 기본은 origin) <리포지터리 url>```  
``` git push -u <리포지터리 이름> <branch 이름> ```  
-u(--set-upstream) : remote repository에 branch를 생성하고 local branch가 remote branch를 tracking하도록 설정

### 3. branch
```
git branch <branch 이름> // branch 생성
git switch <branch 이름> // branch 이동
git branch -d <branch 이름> // branch 삭제
```

### 4. checkout
checkout은 HEAD를 이동하는 역할  
HEAD : git 사용자의 현재 위치

#### 4.1 commit id로 checkout
HEAD만 해당 commit으로 이동(detached HEAD상태가 됨)  
해당 commit에서 새로운 branch를 만들어 사용할 때 보통 사용함.  
```
git checkout <commit id>

git checkout -b <새로운 branch 이름> <commit id> // 새로운 branch도 만들어줌
git checkout -Bg <새로운 branch 이름> <commit id>
``` 

#### 4.2 branch로 checkout
HEAD가 해당 branch가 있는 commit으로 이동
```
git checkout <branch 이름>
```

