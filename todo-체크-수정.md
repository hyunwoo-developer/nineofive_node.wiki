## todo 체크 수정
> Context-type: application/json
```http
PUT todos/:todosIdx
```

#### Request

ex) todos/1

```json
{
    "content": "할일1",
    "checked": 1
}
```

#### Response
> Success :200
```json
{
    "message": "todo 체크 수정 성공",
}
```
> Fail : 400 todo 체크 수정 실패
```json
{
    "message": "todo 체크 수정 실패"
}

```
> Fail : 500 서버 에러
```json
{
    "message": "서버 에러입니다."
}
```