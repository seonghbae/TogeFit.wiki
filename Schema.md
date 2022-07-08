1. Food 

- 이름(name): String
- 탄수화물(carbohydrate): Number
- 단백질(protein): Number
- 지방(fat): Number
- 무게(quantity): Number
- 칼로리(calories): Number

2. User

- 이름(name): String
- 닉네임(nickname): String
- 아이디(userId): String
- 비밀번호(password): String (해쉬화된 비밀번호)
- 이미지(profile_image): String(S3 이미지 URL)

3. 식단 글

- 개인 식단(meals): [meal_list[Object(foodName, quantity)]]
- 예시 <br>
[ <br>
&nbsp;&nbsp;[{foodName:"밥", quantity:100}, {foodName:"김치", quantity: 10}], <br>
&nbsp;&nbsp;[{foodName:"새우깡", quantity:20}, {foodName:"감자", quantity: 30}]<br>
]

- 유저아이디(userId) : String

4. 운동 목록

- 운동 이름: String

5. 루틴

- 유저아이디(userId): String
- 루틴(routines): [Object(루틴이름, 루틴 리스트)]
- 예시 <br>
{<br>
&nbsp;userId: "fud123",<br>
&nbsp;routines: [{routine_name: "하체운동루틴", <br>
&nbsp;&nbsp;routine_list:[ <br>
&nbsp;&nbsp;&nbsp;{name: "스쿼트", count: 3, set: 1, weight: 100}, <br>
&nbsp;&nbsp;&nbsp;{name: "레그 익스텐션", count: 10, set: 4, weight: 30}] <br>
&nbsp;&nbsp;]<br>
}

6. 게시글

- 유저 아이디(userId): String
- 내용(contents): String
- 이미지(post_image): Array[String(S3 이미지 URL)]
- 글 공개(private): Boolean (default: false)
- 태그(tag_list): [Obejct(tagname)]
- 좋아요(like): Number (required: false)
- 댓글(comments): [Object(작성자, 댓글 내용)] (required: false)
- 식단(meal): ObjectID
- 루틴(routine): ObjectID
