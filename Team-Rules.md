## **🤙 Team Rules**

### **⛳ To Do**

- 항상 긍정적인 마인드로 프로젝트에 임하며, 다른 팀원들의 말을 경청하며 원활하게 의사소통 하도록 노력합니다.
- 회의 진행 시, 솔직하게 자신의 의견을 전달하되 다른 팀원들을 존중하며 소통합니다.
- 만약 팀원들 간 이견이 발생 시 의사결정은 다수결로 진행합니다.
- 의견이 2:2로 나누어 졌을 때 사다리 타기, 또는 팀장의 결정으로 최종 결정을 내립니다.
- 건강 문제 등 부득이한 상황 발생 시, 사전에 팀원들에게 사정을 알리고 양해를 구합니다.
- 프로젝트 진행 기간, 합의된 스케쥴을 최우선순위에 두고 전체 미팅 및 공동 작업에 참여합니다.
- 진행 상황을 지속적으로 공유하고, 매일의 작업 내용을 꾸준히(daily) 기록합니다.
- 팀 error 핸들링 역량 향상을 위해, 다음 사항들을 `Error Record Notion` 페이지에 꼼꼼히 기록합니다.
    - 각자가 경험한 error
    - error 해결을 위한 시도들
    - error 해결한 결과 

### **🗓 Schedule**

- **월요일~토요일**<br>

|시간|일정|내용|
|------|---|---|
|09:00 ~ 10:00|스크럼 & merge|하루 동안 각자 할 일을 팀과 나눕니다. merge를 하며 충돌을 해결합니다.|
|10:00 ~ 12:00|Develop|-|
|12:00 ~ 13:00|Lunch|점심 식사 🍱|
|13:00 ~ 18:00|Develop|-|
|18:00 ~ 20:00|Dinner|저녁 식사🍖및 휴식😌|
|20:00 ~ 21:00|Code Review|작성한 코드를 팀원 모두 공개하고, 개선할 점에 대해서 솔직하게 이야기합니다.|
|22:00 ~ |Develop|각자 맡은 업무 및 팀 사정을 고려하여 자율적으로 조정합니다.|

- **일요일** <br>

충분한 휴식을 통해 일주일 동안의 스트레스를 풀고, 새로운 한 주를 위해 자기점검의 시간을 가집니다.<br>
프로젝트 진행 상황을 고려하여, 팀원 합의시 스케줄 규칙은 변동될 수 있습니다. 

### **💣 Not To Do**

- 기본적으로 위에 규정된 TO-DO와 반대되는 언행을 지양합니다.
- 문제가 생기면 너무 오래고민(3~4시간)하거나 부끄러워하지말고 팀원들에게 공유하고 알립니다.
- 팀원들과 상의 없이 push나 merge를 하지 않습니다.
- 시간 약속에 늦거나, 사전 알림 없이 정해진 미팅에 불참하지 않습니다.
- 새벽 1시 이후에 깃헙 setting을 만지지 않습니다. 혹시나 레포지토리가 삭제되는 것을 방지합니다.

## **🧑‍💻 Dev-Rules**

### 📨 커밋 메시지 규칙

커밋 메시지는 제목과 본문으로 나누어 집니다.<br>
다음은 제목과 본문을 작성하는 규칙입니다.

1. 제목과 본문을 한 줄 띄워 분리해 주세요.
2. 제목은 영문 기준 50자 이내로 적어주세요.
3. 제목 첫글자를 대문자로 적어주세요.
4. 제목 끝에 `.` 는 금지합니다.
5. 제목은 명령어로 작성합니다.
6. 본문은 50자마다 줄을 바꿔주세요.
7. 본문은 **어떻게 변경했는지** 보다 **무엇을 변경했는지**, **왜 변경했는지** 에 맞추어 작성하세요.
- 예시
    
    `Feat: Add get data api function !BREAKING CHANGE: change API arguments`
    

### 💻 **코드 작성 주요 규칙**

- 변수·함수명 표기법은 **카멜 표기법**(camel case)를 따릅니다.<br>
(ex. 변수: `userInfo`, 함수: `handleDeleteButton`)
- 코드 기술 우선순위는 다음을 따릅니다:
  - import 기술 순서는 다음과 같고, 알파벳 순으로 정렬합니다:
    - 내부 파일 (ex. 컴포넌트 파일 / CSS 파일 / 이미지 파일 등)
    - 외부 라이브러리 (ex. `axios`, `useSelector` 등)
  - dispatch / navigate 
  - useSelector (store에서 가지고 오는 변수들)
  - 지역 상태(state) (`useState`)
  - useEffect
  - handler 함수 (기능별로 정렬합니다)

- useSelector로 전역상태를 가져올 때, 구조분해 할당을 사용합니다. <br>
(ex. `const { isLogin } = useSelector(state => state.auth);`)

- 구조분해 할당을 사용할 때, 다음 코드 작성법을 따릅니다.<br>
(ex. `const { isLogin } ...` (⭕) / `const {isLogin} ...` (❌))

- if문 소괄호() 작성할 때, 다음 코드 작성법을 따릅니다.<br>
 (ex. `if(!abc || !def) ...` (⭕) / `if( !abc || !def ) ...` (❌))

- if문 작성시 실행문(statement)이 한 줄일 경우, 중괄호를 사용하지 않고 한 줄로 코드를 작성합니다.<br>
 (ex. `if(abc) return abc`)

- store 작성시 종류별, 기능별 등을 고려해서 간결하게 코드를 작성합니다. <br>

- css 기술 우선순위는 다음을 따릅니다.
```
  - z-index  
  - position (ex. absolute, relative)
  - display (ex. flex 옵션 등)
  - width / height / top / left 등 크기 및 위치에 관련된 옵션들
```

- css 기술시, `%` 우선해서 기술합니다.
- css 기술시, 단독 요소인 경우는 `id`를 사용하고 여러 요소에 적용하는 경우는 `className`을 사용한다.
- id와 className 작성시 camel case를 사용합니다. 
```(ex. <h1 id='concertPage'></h1>)```
- css 기술시, `<div>` 남용하지 않는다. 
- css 기술시, Hex 코드를 우선해서 사용합니다. (ex. #C4C4C4) 
- 주석: 개인이 판단했을 때 설명이 필요한 부분에 작성해주세요.
- space는 두 칸, 탭을 사용하지 않습니다.
- 코드가 끝난 마지막에 `;` 사용합니다.
- 오직 single quote만 사용, 템플릿 리터럴은 표현식 사용할때만 사용하세요.
- var 는 사용하지 않습니다.

- 키워드 다음엔 스페이스 하나를 띄워주세요.
- 더 많은 정보는 [https://standardjs.com/rules.html](https://standardjs.com/rules.html) 를 참고하세요.

### 🌿 브랜치 이름 형식

|종류|사용 패턴|특징|
|------|---|---|
|main|main|가장 최신의 배포된 버전|
|dev|develop|릴리즈 계획에 따라서 Github의 기본 브랜치로 지정|
|feature|feature/fe,<br>feature/be|dev에 병합|
|hotfix|hotfix/이슈번호|메인에 병합|

![https://user-images.githubusercontent.com/77230980/138541549-798343be-623d-4ad2-8859-878c421fedb5.jpeg](https://user-images.githubusercontent.com/77230980/138541549-798343be-623d-4ad2-8859-878c421fedb5.jpeg)

### 📃 PR 형식

#### PR 제목 (예시참고)
```
[Client] / In Progress: handleDeleteBtn / #88
[Server] / Done: main page css / #88
```
    
#### PR 본문

- PR 타입(하나 이상의 PR 타입을 선택해주세요)

기능 추가 / 기능 수정 / 기능 삭제 / 의존성, 환경 변수, 빌드 관련 코드 업데이트

- 반영 브랜치

ex) feat/login -> dev

- 변경 사항

ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

- 테스트 결과

ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다.<br>
결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플API를 첨부할 수도 있습니다.

### 📁 파일 & 생성자 이름 - Pascal-case
 
- ClientSide

### ⬇ node & npm 버전 통일

- Node v16.13.0
- NPM v8.3.0

### 📐 Prettier code formatter 설정 통일
```
{
  "tabWidth": 2,
  "endOfLine": "lf",
  "arrowParens": "avoid",
  "singleQuote": true,
  "semi": true,
  "trailingComma": "all",
  "printWidth": 80
}
```