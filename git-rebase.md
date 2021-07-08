## 상황
1. 동일한 develop 브랜치에서 두 feature 브랜치(f1, f2)를 생성해 작업한다.
2. f1이 먼저 develop 브랜치에 머지된다.
3. f2에서 develop의 상황을 반영해야한다.


### How to do
1. develop 브랜치 최신화
```
git checkout develop
git pull develop
```

2. feature를 Rebase
```
git checkout f2
git rebase develop
# if conflict:
    conflict 발생 파일을 직접 해결한다.
    git add <conflict가 발생한 파일>
    git rebase --continue
git merge f2
```

이렇게 하면, f2에서 develop에 최신화된 내용을 받아올 수 있다. 👍