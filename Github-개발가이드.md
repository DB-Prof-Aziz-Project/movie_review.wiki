## GitHub을 이용한 workflow

### 새로운 기능을 추가할 때 이슈를 작성하고, 아래 규칙에 맞게 브랜치를 생성

```$ git checkout -b {name}/feature#{number}```

number : 해당 이슈 번호

ex) ```$ git checkout -b Zzangeun/feature#2```

### 브랜치를 생성할 때에는 dev 브랜치로부터 생성

1️⃣ dev 브랜치로부터 새로운 브랜치를 생성하기 위해서 먼저 dev 브랜치로 이동

```$ git checkout dev```

2️⃣ 원격저장소(origin)에 있는 코드 가져오기(중요!!)

```$ git fetch origin dev```

```$ git merge origin/dev```

3️⃣ 브랜치를 생성

```$ git checkout -b Zzangeun/feature#2```

4️⃣ 작업을 마친 뒤에는 staging area에 올리고, commit

```$ git add test.html```

. 사용 절대 금지🚫

```$ git commit -m "메세지"```

commit 메세지는 간단한 코드 설명 (마침표 금지🚫)

5️⃣ 원격저장소에 push 하기

```$ git push origin Zzangeun/feature#2```

6️⃣ 원본저장소(github)에서 Pull Request를 날리기

Pull Request에 구현한 내용 상세하게 설명하기


### `feature` -> `dev` -> `master`

![img](https://postfiles.pstatic.net/MjAyMDExMTFfMjY1/MDAxNjA1MDc0MDA1MzY2.i97ALyS8av0J060cvfYWfJ_aCnCYoL2b8L5_8tFafLEg.yj7sEJ66hDYeq1Pu8PHp6lwLcQRa1EPLRhDP0x9Uzf0g.PNG.tkddms4199/KakaoTalk_Photo_2020-11-11-14-51-12.png?type=w773)