Welcome to the backend-webtech-final wiki!

# Product

ในส่วนของ product พวกเราจะมีการสร้าง personas, UI flows ที่ https://miro.com/app/board/o9J_lzIB8Sw=/

## Personas
![personas](https://cdn.discordapp.com/attachments/879655207531847730/906909238050304030/My_First_Board.jpg)

## UI Flows
![UI flows](https://cdn.discordapp.com/attachments/879655207531847730/906909490971029534/My_First_Board1.jpg)

## Feature Testing (BackEnd)

[GitHub](https://github.com/webtech-final/backend-tetris-websocket) | backend-tetris-websocket

ทดสอบเว็บไซต์ (สำหรับ Admin) โดยใช้ Feature Testing ของ Laravel

สำหรับทดสอบการเข้าถึงส่วนต่าง ๆ ภายในเว็บไซต์ เช่น Login, Item, PointRate

![BackEnd Feature Testing](https://cdn.discordapp.com/attachments/879655207531847730/907024219093762088/unknown.png)

ตัวอย่าง Method ทดสอบอันที่ 1

ขณะที่ Login เมื่อเข้าถึงเว็บไซต์ด้วยลิงค์ http://35.198.217.27:8000/

เว็บไซต์จะต้อง Redirect ไปที่ http://35.198.217.27:8000/items

![test_access_slash_path()](https://cdn.discordapp.com/attachments/879655207531847730/907028434935513148/unknown.png)

ตัวอย่าง Method ทดสอบอันที่ 2

ขณะที่ยังไม่ได้ทำการ Login เมื่อเข้าถึงเว็บไซต์ด้วยลิงค์ http://35.198.217.27:8000/login

เว็บไซต์จะต้อง Response ด้วย HTTP status codes 200

![test_access_login_page_with_no_auth()](https://cdn.discordapp.com/attachments/879655207531847730/907032476323569745/unknown.png)

# Process

https://tetris-vs.atlassian.net/jira/software/projects/TV/boards/1

ในส่วนของ burn down chart ที่ถูกจะเป็นดังรูปด้านล่าง
![burn down chart](https://cdn.discordapp.com/attachments/879655207531847730/905474256052293682/burn_down_chart.png)