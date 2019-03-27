Welcome to FriendZone if you wish to get access to access our API please contact any of us and will give you your credentials:

```
Hamdi Yusuf hyusuf@ualberta.ca
Abdurahman Hersi abdurahm@ualberta.ca
Yi Zhang yi16@ualberta.ca
Yonael Bekele yonael@ualberta.ca
Yuqi Zhang yuqi8@ualberta.ca
```
```
Currently our API serves the following endpoints:
1. https://project-cmput404.herokuapp.com/api/auth/login
2. https://project-cmput404.herokuapp.com/api/authors
3. https://project-cmput404.herokuapp.com/api/authors/<author_id>
4. https://project-cmput404.herokuapp.com/api/auth/login
5. https://project-cmput404.herokuapp.com/api/authors/posts
6. https://project-cmput404.herokuapp.com/api/posts
7. https://project-cmput404.herokuapp.com/api/authors/<author_id>/posts
8. https://project-cmput404.herokuapp.com/api/posts/<pk>
9. https://project-cmput404.herokuapp.com/api/posts/<pk>/comments
10. https://project-cmput404.herokuapp.com/api/friendRequest
11. https://project-cmput404.herokuapp.com/api/friendResult
12.https://project-cmput404.herokuapp.com/api/unfriend
```

```
# Login Endpoint
***
##  Endpoint: https://project-cmput404.herokuapp.com/api/auth/login
Use this endpoint to get a token so that you can access our other endpoints
```
```
POST /api/auth/login
HOST: https://project-cmput404.herokuapp.com
Content-Type: application/json
```

```
Example:
Body:
[
    {
        "userName": "team1",
        "password": "abcd",
    },
]
```
```
Response:
[
    {
    "user": {
        "id": 2,
        "username": "team1",
        "email": ""
    },
    "token": "adc8eabfee5bdb9b2af81d9dd00f1067666386da218e4f4f7e1f6db99f3db914", Use this token
    "isActive": true
   }
]
```


```
# Author Endpoints
***
##  Endpoint: https://project-cmput404.herokuapp.com/api/authors
```
```
Purpose: Retrieves all authors hosted on the server
REST Methods: GET
```
```
GET /api/authors/ HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token adc8eabfee5bdb9b2af81d9dd00f1067666386da218e4f4f7e1f6db99f3db914
Content-Type: application/json
```
```
Response:
[
   {
       "url": "http://127.0.0.1:8000/api/author/26b6eabd-2a27-4186-8d4b-f2b71f108472",
       "pk": "26b6eabd-2a27-4186-8d4b-f2b71f108472",
       "firstName": "John",
       "lastName": "Doe",
       "userName": "j_doe",
       "hostName": "http://127.0.0.1:8000",
       "githubUrl": "https://github.com/jdoe"
    },
    {
       "url": "http://127.0.0.1:8000/api/author/23284e65-ab03-4da1-9a20-1944ec78f3e8",
       "pk": "23284e65-ab03-4da1-9a20-1944ec78f3e8",
        "firstName": "Adam",
        "lastName": "Johnson",
        "userName": "ajoe",
        "hostName": "http://127.0.0.1:8000",
        "githubUrl": "https://github.com/ajoe"
    }
]
```

## Endpoint: https://project-cmput404.herokuapp.com/api/author/<author_id>
```
Purpose: Retrieves details and update author profile hosted on the server
REST Methods: GET PUT(Only Used Locally)
```
```
GET /api/authors/<author_id>/ HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token adc8eabfee5bdb9b2af81d9dd00f1067666386da218e4f4f7e1f6db99f3db914
Content-Type: application/json
```
```
Response:
[
    {
        "url": "http://127.0.0.1:8000/api/author/26b6eabd-2a27-4186-8d4b-f2b71f108472",
        "pk": "26b6eabd-2a27-4186-8d4b-f2b71f108472",
        "firstName": "John",
        "lastName": "Doe",
        "userName": "j_doe",
        "hostName": "http://127.0.0.1:8000",
        "githubUrl": "https://github.com/jdoe"
    },
]
```
```
PUT /api/author/<author_id>/ HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token adc8eabfee5bdb9b2af81d9dd00f1067666386da218e4f4f7e1f6db99f3db914
Content-Type: application/json
[
    {
        "url": "http://127.0.0.1:8000/api/author/26b6eabd-2a27-4186-8d4b-f2b71f108472",
        "pk": "26b6eabd-2a27-4186-8d4b-f2b71f108472",
        "firstName": "John",
        "lastName": "Doe",
        "userName": "Jdoe", ***update
        "hostName": "http://127.0.0.1:8000",
        "githubUrl": "https://github.com/jdoe"
    },
]
Response:

{
        "query":"Update Author Details",
        "success":True,
        "message":"Updated Information",

}
```

# Post Endpoints
## **Endpoint: https://project-cmput404.herokuapp.com/api/author/posts**
```
Purpose: Retrieves posts visible to current authenticated author on remote server.This will retrieve friends
posts and permitted posts visible to user. To get public posts go to the endpoint below this 
REST Methods: GET
```
```
GET /api/author/posts/?author=<author_url>(this is the url of the remote author) HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token adc8eabfee5bdb9b2af81d9dd00f1067666386da218e4f4f7e1f6db99f3db914
Content-Type: application/json
```
```
Response:
{
    "query": "posts",
    "posts": [
        [
            {
                "postid": "2e5430f2-49f6-491d-829f-40d18fb38e55",
                "publicationDate": "2019-03-14T06:00:31Z",
                "title": "sss",
                "source": "http://127.0.0.1:8000/",
                "origin": "http://127.0.0.1:8000/",
                "contentType": "text/plain",
                "author": {
                  "url": "http://127.0.0.1:8000/api/author/26b6eabd-2a27-4186-8d4b-
                   f2b71f108472",
                   "pk": "26b6eabd-2a27-4186-8d4b-f2b71f108472",
                    "firstName": "Adam",
                    "lastName": "Johnson",
                    "userName": "adam12",
                    "hostName": "http://127.0.0.1:8000",
                    "githubUrl": "https://github.com/adam12"
                },
                "content": "asdfklajdfkljasl",
                "permission": "P",
                "categories": [],
                "unlisted": false,
                "visibleTo": [
                    {
                        "post": "2e5430f2-49f6-491d-829f-40d18fb38e55",
                        "author": "23284e65-ab03-4da1-9a20-1944ec78f3e8"
                    }
                ]
            }
        ],
        [
            {
                "postid": "3165d57f-884a-4605-bc56-59cb4f852d9c",
                "publicationDate": "2019-03-14T07:55:19Z",
                "title": "abab",
                "source": "http://127.0.0.1:8000/",
                "origin": "http://127.0.0.1:8000/",
                "contentType": "text/plain",
                "author": {
                    "url": "http://127.0.0.1:8000/api/author/26b6eabd-2a27-4186-8d4b-
                     f2b71f108472",
                    "pk": "26b6eabd-2a27-4186-8d4b-f2b71f108472",
                    "firstName": "Adam",
                    "lastName": "Johnson",
                    "userName": "adam12",
                    "hostName": "http://127.0.0.1:8000",
                    "githubUrl": "https://github.com/adam12"
                },
                "content": "sfsfsf",
                "permission": "F",
                "categories": [],
                "unlisted": false,
                "visibleTo": [
                    {
                        "post": "3165d57f-884a-4605-bc56-59cb4f852d9c",
                        "author": "23284e65-ab03-4da1-9a20-1944ec78f3e8"
                    }
                ]
            }
        ]
    ]
}
```

## **Endpoint: https://project-cmput404.herokuapp.com/api/posts**
```
Purpose: Retrieves all public posts hosted on the server
REST Methods: GET
```

```
GET /api/posts/ HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token adc8eabfee5bdb9b2af81d9dd00f1067666386da218e4f4f7e1f6db99f3db914
Content-Type: application/json
```
```
Response:
[
      {
        "postid": "19203f9d-48cb-44f9-80ee-42baebb03fe7",
        "publicationDate": "2019-03-15T07:54:40Z",
        "title": "asdasda",
        "source": "http://127.0.0.1:8000/",
        "origin": "http://127.0.0.1:8000/",
        "contentType": "text/plain",
        "author": {
            "url": "http://127.0.0.1:8000/api/author/88b51df2-d0ad-4ce0-8506-9039a46dba21",
            "pk": "88b51df2-d0ad-4ce0-8506-9039a46dba21",
            "firstName": "John",
            "lastName": "Doe",
            "userName": "Jdoe",
            "hostName": "http://127.0.0.1:8000",
            "githubUrl": "https://github.com/jdoe"
        },
        "content": "safdasfa",
        "permission": "P",
        "categories": [],
        "unlisted": false,
        "visibleTo": []
    }
]
```
## **Endpoint: https://project-cmput404.herokuapp.com/api/posts/<post_id>**

```
Purpose: Retrieves updates and deletes a post of an authorized author
REST Methods: GET PUT(For local use) DELETE(for local use)
```

```
GET /api/posts/<post_id>/ HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json
```
```
Response:
[
      {
        "postid": "19203f9d-48cb-44f9-80ee-42baebb03fe7",
        "publicationDate": "2019-03-15T07:54:40Z",
        "title": "asdasda",
        "source": "http://127.0.0.1:8000/",
        "origin": "http://127.0.0.1:8000/",
        "contentType": "text/plain",
        "author": {
            "url": "http://127.0.0.1:8000/api/author/88b51df2-d0ad-4ce0-8506-9039a46dba21",
            "pk": "88b51df2-d0ad-4ce0-8506-9039a46dba21",
            "firstName": "John",
            "lastName": "Doe",
            "userName": "Jdoe",
            "hostName": "http://127.0.0.1:8000",
            "githubUrl": "https://github.com/jdoe"
        },
        "content": "safdasfa",
        "permission": "P",
        "categories": [],
        "unlisted": false,
        "visibleTo": []
    }
]
```
```
PUT /api/posts/<post_id>/ HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json
```
```
[
      {
        "postid": "19203f9d-48cb-44f9-80ee-42baebb03fe7",
        "title": "Hello there", ***Changed
        "source": "http://127.0.0.1:8000/",
        "origin": "http://127.0.0.1:8000/",
        "contentType": "text/plain",
        "content": "safdasfa",
        "permission": "P",
        "unlisted": false,
    }
]
```
```
Response:
         {
             "query": "Update Post"
             "success": True
             "message": "Updated your Post"
         }

```
```
DELETE /api/posts/<post_id>/ HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json
```
```
Response:

      {
        "query": "Delete Users Post"
        "success": True
        "message": "Deleted your Post"
      }

```
## **Endpoint: https://project-cmput404.herokuapp.com/api/posts/<post_id>/comments**
```
Purpose: Retrieves and makes comments to a specified post.
REST Methods: GET POST
```
```
GET /api/posts/<post_id>/comments/ HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json
```
```
Response:
{
    "query": "Get Post Comments",
    "success": true,
    "comments": []
}

```
```
POST /api/posts/<post_id>/comments/ HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json
```
```
{
    "comment": "Hey there",
    "contentType": "text/plain",
    "url": "https://127.0.0.1:8000/api/authors/5ddc1228-3830-41fd-aa95-83d80e9af76d"

}

```
```
Response:

        {
          "query": "Create Comment",
          "success": true,
          "message": "Comment created"
        }
```
# Friends Endpoints
8. https://project-cmput404.herokuapp.com/api/friendRequest
9. https://project-cmput404.herokuapp.com/api/friendResult
10.https://project-cmput404.herokuapp.com/api/unfriend

## **Endpoint: https://project-cmput404.herokuapp.com/api/friendResult**
```
Purpose: reject of accept one friend request of mine
REST Methods: POST
```
```
POST /api/unfriend HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json
```
```
{
    "from_author": "author pk(primary key)",
    "to_author": "author pk(primary key)",
}
```
```
Response: HTTP status code 200 for success
          HTTP status code 404,405 for failure
```

## **Endpoint: https://project-cmput404.herokuapp.com/api/friendResult**
```
Purpose: reject of accept one friend request of mine
REST Methods: POST
```
```
POST /api/friendResult HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json
```
```
{
    "from_author": "author pk(primary key)",
    "to_author": "author pk(primary key)",
    "accepted": "Bool value",
    "regected": "Bool value"
}
```
```
Response: HTTP status code 200 for success
          HTTP status code 404,405 for failure
```

## **Endpoint: https://project-cmput404.herokuapp.com/api/friendRequest**
```
Purpose: send a friend request from author to author, also follow automaticly
REST Methods: POST
```
```
POST /api/friendRequest HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json
```
```
{
    "from_author": author pk(primary key),
    "to_author": author pk(primary key),
}
```
```
Response: HTTP status code 200/201 for success
          HTTP status code 4xx for failure
```
## **Endpoint: http://service/author/<authorid>/friends/<authorid2>**
```
Purpose: check whether <authorid> and <authorid2> are friends
REST Methods: GET
```
```
GET /api/author/<authorid>/friends/<authorid2> HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json
```
```
{
    Null
}
```
```
Response:
{
  "query":"Friends",
  "authors": [
    "authorid1",
    "authorid2"
  ]
  "friends": BoolValue
}
```
## **Endpoint: http://service/author/<authorid>/friends/**
```
Purpose: get all frineds of a <authorid>
REST Methods: GET
```
```
GET /api/authors/<authorid>/friends/ HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json
```
```
{
    Null
}
```
```
Response:
{
  "query":"Friends",
  "authors": [
    "authorid1",
    "authorid2"
    ...
  ]
}
```

