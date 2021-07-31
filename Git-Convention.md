# Branch Role

- main: 배포용
- develop: 완성된 기능 모음용
- task-branches: 기능, 버그 수정 등 작업용
- hotfix: 배포 후에 생기는 급한 문제용



</br>



# Branch Naming Rule

- {행위}/{이슈번호}-{진행하는 내용} 의 포맷으로 브랜치 명을 작성한다.

- Prefix

  >1. feature: 새로운 기능 추가 작업 
  >2. update: 기능 개선 작업
  >3. fix: 버그 수정 작업
  >4. chore: 코드 포맷, 정렬, 잡다한 작업
  >5. docs: 문서 작업

``` ex) feature/1-sign-up ```



</br>



# Issue Rule

- 작업 시작 전 Issue 생성이 선행되어야 한다. Issue는 작업 단위, 기능 단위로 생성하며 생성 후 표시되는 Issue Number를 참조하여 Branch Name과 Commit Message를 작성한다.
- 이슈의 제목에는 기능의 대표적인 설명을 적고, 내용에는 세부적인 내용 및 작업 진행 상황을 작성한다.

```
[FEAT] 회원가입 구현
[DEBUG] SignUpService 버그 수정
```



</br>



# Commit Message Rule

- Commit Message는 영어로 작성하는 것을 원칙으로 하되, 의미 전달이 어려운 경우 한글을 사용한다.

`[<PREFIX>] <Issue_Number> - <Description>` 의 양식을 준수한다.

>- **FIX** : 버그, 오류 해결 `[FIX] #10 - callback error`
>- **ADD** : Feat 이외의 부수적인 코드 추가, 라이브러리 추가와 같은 작업 `[ADD] #11 - LoginActivity` `[ADD] #12 - CircleImageView Library`
>- **FEAT** : 새로운 기능 구현 `[FEAT] #11 - google login`
>- **DEL** : 쓸모없는 코드 삭제 `[DEL] #12 - unnecessary import package`
>- **DOCS** : README나 WIKI 등의 문서 개정 `[DOCS] update readme`
>- **REFACTOR** : 내부 로직은 변경 하지 않고 기존의 코드를 개선하는 리팩토링 시 `[REFACTOR] #15 - Field Injection to Constructor Injection`
>- **CHORE** : 그 이외의 잡일/ 버전 코드 수정, 패키지 구조 변경, 파일 이동, 가독성이나 변수명, reformat 등 `[CHORE] #20 - delete unnecessary import package` 
>- **TEST** : 테스트 코드 추가



```
[접두어] #이슈번호 - 내용<br>
세부내용<br>
각주<br>
```

```
[FEAT] #11 - google login

- Use Firebase Auth (http://example.com/reference)
- Need refactor code

See Also : #100, #120
```



</br>



# Pull Request Rule

- develop, main으로 merge할 때에는 Pull Request와 다른 팀원의 Code Review가 필요하다. Pull Request의 내용에는 변경된 사항에 대한 설명이 작성되어야 한다.

- Pull Request를 날리기 전에 rebase를 통해 Conflict를 해결한 뒤 풀리퀘를 날린다.

