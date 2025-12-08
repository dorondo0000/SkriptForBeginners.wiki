Skript로 코드를 작성하기 위해 필요한 8가지의 개념에 대해 설명한다.<br>
만약 Skript가 처음이라면, 해당 강의를 완벽히 이해하려고 노력할 필요는 없다.

## 종류
Event<br>
Condition<br>
Section<br>
Effect<br>
Expression<br>
Type<br>
Structure<br>
Function<br>

## 들여쓰기 기반 섹션 처리
Skript는 들여쓰기를 기준으로 섹션을 구분한다. 여기서 들여쓰기와 섹션이 각각 무엇인지 알아보자.
### 섹션(Section)
다음과 같은 문장을 생각해보자.
`만약 A라면 B해, 그리고 C해`
이는 해석에 따라 두가지 의미가 생길 수 있다.<br>
<br>
만약 A라면 -> B해<br>
그리고 C해
<br><br>
만약 A라면 -> B해 그리고 C해<br><br>
이를 Skript에서는 다음과 같은 형태로 표현한다
```
만약 A라면:
  B한다
C한다

만약 A라면:
  B한다
  C한다
```
ㅁㄴㅇㄹ