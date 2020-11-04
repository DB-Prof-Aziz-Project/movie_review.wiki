# GitHub을 이용한 workflow

# 새로운 기능을 추가할 때 이슈를 작성하고, 아래 규칙에 맞게 브랜치를 생성

```$ git checkout -b {name}/feature#{number}```

number : 해당 이슈 번호

ex) ```$ git checkout -b Zzangeun/feature#2```

### 브랜치를 생성할 때에는 dev 브랜치로부터 생성

dev 브랜치로부터 새로운 브랜치를 생성하기 위해서 먼저 dev 브랜치로 이동

```$ git checkout dev```

원격저장소(origin)에 있는 코드 가져오기(중요!!)

```$ git fetch origin dev```

브랜치를 생성

```$ git checkout -b Zzangeun/feature#2```

작업을 마친 뒤에는 staging area에 올리고, commit

```$ git add test.html```

⚠️ . 사용 절대 금지 ⚠️

```$ git commit```

commit 메세지는 편하신 언어로 작성합니다. (마침표X)

Ex) 스켈레톤 코드를 작성

```$ git push origin {name}/issue{num}```

그 다음 원본저장소으로 오셔서 Pull Request를 날려주세요.

Pull Request 제목은 관련 Issue와 같은 제목으로 하면 좋을 거 같아요.

안에 구현한 내용도 상세하게 적어주시면 코드리뷰에 큰 도움이 됩니다!!

## 원본 저장소로부터 최신 소스 받아오기
local의 dev 브랜치로 이동해서 최신 소스를 받아옵니다.

```$ git checkout dev```

```$ git fetch upstream```

```$ git merge upstream/dev```
