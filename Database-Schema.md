![](https://imgur.com/J58N3Cr.png)

## **Schema**


**POSTS**
|PK|title|imgUrl|userId|content|createdAt|

**COMMENTS**
|PK|userId|postId|content|createdAt|

**POSTS** --(1:many relationship through _postId_)--> **COMMENTS**

**USERS** --(1:many relationship through _userId_)--> **POSTS**

**Comments** --(1:1 relationship through _userId_)--> **USERS**