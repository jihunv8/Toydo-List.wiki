| method | url | description | 
| -- | -- | -- |
| POST | /users/new-user | 회원 가입 |
| POST | /users/login | 로그인 |
| POST | /todos | to do 추가 |
| GET | /todos | to do 목록 조회 <br/> ?fiter=all : 전체 보기 (쿼리문 생략시 기본값) <br/> ?filter=done : 완료만 보기 <br/> ?filter=not-started : 미완료만 보기 |
| GET | /todos/:todo-id | to do 상세보기 |
| PUT | /todos/:todo-id | to do 제목과 내용 수정 |
| PUT | /todos/:todo-id/is-done | to do 완료/미완료 상태 설정 |
| DELETE | /todos/:todo-id | to do 삭제 |
