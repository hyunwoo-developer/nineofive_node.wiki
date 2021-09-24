## 전체 todo 조회
> Context-type: application/json
```http
GET todos
```

#### Request
X

#### Response
> Success :200
```json
{
    "message": "전체 todo 조회 성공",
   "data": [
        {
            "todosIdx": 1,
            "content": "할일 1",
            "checked": 0
        },
        {
            "todosIdx": 2,
            "content": "할일 2",
            "checked": 0
        },
        {
            "todosIdx": 3,
            "content": "할일 8",
            "checked": 0
        },
        ...
    ]
}
```
> Fail : 400 전체 todo 조회 실패
```json
{
    "message": "전체 todo 조회 실패"
}

```
> Fail : 500 서버 에러
```json
{
    "message": "서버 에러입니다."
}
```