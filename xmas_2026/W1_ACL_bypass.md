---
tags:
  - web_application
  - nginx
  - reverse-proxy
  - acl-bypass
  - ctf
---
#BloodyXmas2026
# W1 - Simple ACL from Half Year CTF 2024
>We protect our admin panel with an Nginx reverse proxy. Every request goes to the app on port 3000, except `/admin`, which is blocked:
```
location / {
	proxy_pass http://localhost:3000;
}
location /admin {
	deny_all;
}
localtion /admin/ {
	deny_all;
}
```

โจทย์บอกว่ามีการใช้งาน [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy) โดยที่ flag จะอยู่ที่หน้า `/admin` โดยที่มีการ block request ที่เกี่ยวข้องไว้ทั้ง `/admin` และ `/admin/` 
## What a problem?
ช่องโหว่นี้เกิดจากการ Nginx และ Node ที่จัดการ request url ได้ไม่ดีทำให้สามารถส่ง payload เพื่อ bypass ไปยัง `/admin` ได้

### Trim function
`trim()` function ใน node จะมอง `\xA0` เป็น string ทำให้ payload ผ่านเงื่อนไขของ ACL ใน reverse proxy แต่เมื่อประมวลผลใน backend จะตัด `\xA0` ออกไป
![[Pasted image 20261208013407.png]]
สาเหตุที่ต้องเป็น `\xA0` เพราะ byte `\xA0` ใน Latin-1 คือ **non-breaking space (NBSP)** หรือช่องว่างนั้นเอง

![[Pasted image 20261204201125.png]]

The flag is web{e4760dc0ad8a221641cdd17611adbf19}

## How to Prevent ?
- ใช้ regex ให้ match กัน จะได้กัน case-sensitive, path อื่นๆ ที่ไม่เข้าเงื่อนไขออกไป
```
location ~* ^/admin {
    deny all;
}
```
- ทำ Path normalization เพื่อให้ request url อยู่ในรูปแบบที่ต้องการ ตัดส่วนที่อันตรายออก อย่างพวก `//`, `.`, กันพวก path traversal หรือ url-encoded characters 
## Reference
- https://hackmd.io/@winky/H1yxdqj2ll
- https://rafaxlabs.com/articles/exploiting-http-parsers-inconsistencies/
