Project description:
 simple api to manage posts and usrers
------------------------------------------
Setup instructions:
1-mkdir backend-assignment
2-cd backend-assignment
3-npm install express sequelize sqlite3
4-npm install --save-dev sequelize-cli nodemon
5-npx sequelize-cli init
6-npx sequelize-cli model:generate --name User --attributes name:string,email:string
7-npx sequelize-cli model:generate --name Post --attributes title:string,content:text,userId:integer
-----------------------------------------------------------------------------------------------------
How to run the project:
1-npm install sqlite3
2-npx sequelize-cli db:migrate
3-node app.js
Server running on port 3000
--------------------------------
endpoints:
1-post/users
2-post/posts

methods:
1-post
2-delete
3-put
--------------------------------
Sample request:
users:
{
  "name": "Ahmad",
  "email": "ahmad@example.com"
}
posts:
{
  "title": "First Post",
  "content": "Hello world",
  "userId": 3
}