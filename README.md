# 허용 목록

`allow.json`에 적힌 PC에서만 프로그램이 켜진다. 프로그램은 켤 때마다
<https://nathaniel7687.github.io/sol-indicator-access/allow.json> 을 읽는다.

## 사람 추가·PC 추가

1. 받는 사람이 프로그램을 켜면 PC 코드(`XXXX-XXXX-XXXX-XXXX`)가 보인다. 그 코드를 받는다.
2. `allow.json`의 `users`에 적는다. `name`은 별칭(이 파일은 누구나 볼 수 있다), `pcs`는 허용할 PC 코드들이다. `pcs`에 넣어 주는 수가 그 사람의 PC 대수 제한이다.

```json
{
  "users": [
    { "name": "a", "pcs": ["1111-2222-3333-4444"] },
    { "name": "b", "pcs": ["5555-6666-7777-8888", "9999-AAAA-BBBB-CCCC"] }
  ]
}
```

3. 커밋하고 올린다(GitHub 웹에서 바로 고쳐도 된다). 반영까지 10분쯤 걸릴 수 있다.

## 빼기

그 사람 줄이나 PC 코드를 지우고 올린다. 다음 실행부터 켜지지 않는다.

쉼표·따옴표가 틀리면 아무도 켜지 못하니, 올리기 전에 JSON 모양을 확인한다.
