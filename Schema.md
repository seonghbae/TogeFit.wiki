1. Food 

- 이름: string
- 탄수화물: int
- 단백질: int
- 지방: int
- 무게: int
- 칼로리: int

2. User

- 이름: string
- 닉네임: string
- 아이디: string
- 비밀번호: string
- 이미지: string(S3 사용)

3. 식단 글

- 개인 식단: [][]
- ex: 
[ <br>
&nbsp;&nbsp;[{foodName:"밥", quantity:100}, {foodName:"김치", quantity: 10}], <br>
&nbsp;&nbsp;[{foodName:"새우깡", quantity:20}, {foodName:"감자", quantity: 30}]<br>
]

- 유저 : 아이디(string)

4. 운동 목록

- 이름: string

5. 루틴

- 루틴 이름: string
- 루틴 : [루틴이름, 루틴 리스트]
- 유저: 아이디(string)
- ex: 
{<br>
&nbsp;userId: "fud123",<br>
&nbsp;routines: [{routine_name: "하체운동루틴", <br>
&nbsp;&nbsp;routine_list:[ <br>
&nbsp;&nbsp;&nbsp;{name: "스쿼트", count: 3, set: 1, weight: 100}, <br>
&nbsp;&nbsp;&nbsp;{name: "레그 익스텐션", count: 10, set: 4, weight: 30}] <br>
&nbsp;&nbsp;]<br>
}

6. 게시글

- 유저 아이디: string
- 내용: string
- 이미지: string(S3 사용)
- 좋아요: int (required: false)
- 댓글: string (required: false)
- 식단: ObjectID
- 루틴: ObjectID