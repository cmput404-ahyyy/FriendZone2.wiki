Welcome to FriendZone if you wish to get access to access our API please contact any of us and will give you your credentials:

Hamdi Yusuf hyusuf@ualberta.ca
Abdurahman Hersi abdurahm@ualberta.ca
Yi Zhang yi16@ualberta.ca
Yonael Bekele yonael@ualberta.ca
Yuqi Zhang yuqi8@ualberta.ca

Currently our API serves the following endpoints:

1. https://project-cmput404.herokuapp.com/api/authors
2. https://project-cmput404.herokuapp.com/api/authors/<author_id>
3. https://project-cmput404.herokuapp.com/api/authors/posts
4. https://project-cmput404.herokuapp.com/api/posts
5. https://project-cmput404.herokuapp.com/api/authors/<author_id>/posts
6. https://project-cmput404.herokuapp.com/api/posts/<pk>
7. https://project-cmput404.herokuapp.com/api/posts/<pk>/comments
8. https://project-cmput404.herokuapp.com/api/FriendRequest 
9.https://project-cmput404.herokuapp.com/api/author/<authorid>/friends/<authorid2> IN PROGRESS
10. https://project-cmput404.herokuapp.com/service/author/<authorid>/friends  IN PROGRESS

# Author Endpoints
***
## **Endpoint: https://project-cmput404.herokuapp.com/api/authors**
Purpose: Retrieves all authors hosted on the server
REST Methods: GET
***
GET /api/posts HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json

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


## **Endpoint: https://project-cmput404.herokuapp.com/api/author/<author_id>**
Purpose: Retrieves details and update author profile hosted on the server
REST Methods: GET PUT 
***
GET /api/posts HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json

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
PUT /api/posts HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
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

# Post Endpoints
## **Endpoint: https://project-cmput404.herokuapp.com/api/author/posts**
Purpose: Retrieves posts visible to current authenticated Author 
REST Methods: GET POST 
***
GET /api/posts HTTP/1.1
HOST: https://project-cmput404.herokuapp.com
Authorization: Token f74b52ca8f7463a4654c4511c8f82ed3bb8f54abe00f692ae74df1c1df0e8c60
Content-Type: application/json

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
                    "url": "http://127.0.0.1:8000/api/author/26b6eabd-2a27-4186-8d4b-f2b71f108472",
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
                    "url": "http://127.0.0.1:8000/api/author/26b6eabd-2a27-4186-8d4b-f2b71f108472",
                    "pk": "26b6eabd-2a27-4186-8d4b-f2b71f108472",
                    "firstName": "Adam",
                    "lastName": "Johnson",
                    "userName": "adam12",
                    "hostName": "http://127.0.0.1:8000",
                    "githubUrl": "https://github.com/adam12"
                },
                "content": "sfsfsf",
                "permission": "P",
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


 