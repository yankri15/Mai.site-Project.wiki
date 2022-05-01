# Architecture Diagrams

![Architecture Diagrams](https://user-images.githubusercontent.com/79564995/158575763-b270780d-8032-4736-898b-46d7476e35c0.png)

# DataBase
Working with Firebase (json file)
```json
"Collection"{
   "users":{
      "name": String,
      "email" : String,
      "neighborhood" : String,
      "date of birth": Date,
      "image": Object,
      "interests": String(List),
      "about myself": String,
      "projects": String(List),
      "admin (Y/N)": Boolean,
      "status": Integer"
   },
   "projects":{
      "project id": String,
      "creator": User,
      "partners": User(List),
      "name": String,
      "subject": String,
      "location": String,
      "description": String,
      "progress": Double,
      "last updated": Date,
      "images":{
         "stage id": String,
         "link":: String(uri)
      }
   },
   "posts":{
      "post id": String,
      "project id": String,
      "stage id": String,
      "progress": Double,
      "likes": int,
      "comment":{
         "comment id": String,
         "comment text": String,
         "time":Time
      }
   },
   "forum":{
      "subject (id)":{
         "thread":{
            "comment":{
               "user id": String,
               "text": String,
               "time":Time
            }
         }
      }
   }
}
```






# Risk Management

| **Risk description** | **Owner** | **Possible Impact** | **Prob (%)**|   Impact (L,M,H,VH) | Risk Code  | Mitigation Plan|
|    :---:             |  :---: |   ---   |    :---:      |  :---:     |    ---    |     :---:     |
|Bigger project then expected (Limited time) |All team members |The project will not end in time, some essential features won't be developed |95%| VH|<img src = "https://camo.githubusercontent.com/e26b2a114b7ce582ba871ade899953553c63b771d247bc30d451dabfbfcd44f8/68747470733a2f2f63646e31312e626967636f6d6d657263652e636f6d2f732d6866686f6d6d352f696d616765732f7374656e63696c2f3132383078313238302f70726f64756374732f3138302f3435312f536f6c69645f5265645f53697a65645f5f32353231342e313530373735343531392e6a70673f633d3226696d6279706173733d6f6e" width = "100px" height= "50px"/>|Weekly prioritize list|
|All programmers aren't familiar with the framework| All team members| The project can't start| 90% | VH | <img src = "https://camo.githubusercontent.com/e26b2a114b7ce582ba871ade899953553c63b771d247bc30d451dabfbfcd44f8/68747470733a2f2f63646e31312e626967636f6d6d657263652e636f6d2f732d6866686f6d6d352f696d616765732f7374656e63696c2f3132383078313238302f70726f64756374732f3138302f3435312f536f6c69645f5265645f53697a65645f5f32353231342e313530373735343531392e6a70673f633d3226696d6279706173733d6f6e" width = "100px" height= "50px"/>| All the programmers should learn React Native |
|All programmers don't own an iphone| All team members| The project can't be tested on ios| 85% | VH | <img src = "https://camo.githubusercontent.com/e26b2a114b7ce582ba871ade899953553c63b771d247bc30d451dabfbfcd44f8/68747470733a2f2f63646e31312e626967636f6d6d657263652e636f6d2f732d6866686f6d6d352f696d616765732f7374656e63696c2f3132383078313238302f70726f64756374732f3138302f3435312f536f6c69645f5265645f53697a65645f5f32353231342e313530373735343531392e6a70673f633d3226696d6279706173733d6f6e" width = "100px" height= "50px"/>| The team will get an Apple device |
|Other commitments | All team members| Can delay the project | 60% | H |<img src = "https://camo.githubusercontent.com/94fab956c7985ee9bfaa5387db42138120f6f1d996647e11c4c29804fe26d09b/68747470733a2f2f7669676e657474652e77696b69612e6e6f636f6f6b69652e6e65742f73796d626f6c69736d2f696d616765732f342f34332f4f72616e67652e706e672f7265766973696f6e2f6c61746573743f63623d3230313430383138313230303436" width = "100px" height= "50px"/> | Time managment |
|New features the will come up during the devlopment| PO | can cause a delay | 40% | M |<img src = "https://camo.githubusercontent.com/efdfa4c72a007af401f00b83c5e539cab863a6cc6834cd1200ebf4ef7e721fa7/68747470733a2f2f73746f6666652e6b61776169696661627269632e636f6d2f696d616765732f70726f647563745f696d616765732f6c617267655f696d672f736f6c69642d79656c6c6f772d6661627269632d526f626572742d4b6175666d616e2d5553412d4369747275732d3137393438332d312e4a5047" width = "100px" height= "50px"/> | Good planing|
|Disproportional requirements| All team members | Can delay the project and cause frustration among the developers| 30% | M | <img src = "https://camo.githubusercontent.com/efdfa4c72a007af401f00b83c5e539cab863a6cc6834cd1200ebf4ef7e721fa7/68747470733a2f2f73746f6666652e6b61776169696661627269632e636f6d2f696d616765732f70726f647563745f696d616765732f6c617267655f696d672f736f6c69642d79656c6c6f772d6661627269632d526f626572742d4b6175666d616e2d5553412d4369747275732d3137393438332d312e4a5047" width = "100px" height= "50px"/>| Open comunication with the client|
|Unsatisfied Client|All team members|None|10%|L| <img src = "https://camo.githubusercontent.com/e8e3c21199dee5058a523fcace24b78083ff594b95accbff64e557582b97302e/68747470733a2f2f696d616765732d6e612e73736c2d696d616765732d616d617a6f6e2e636f6d2f696d616765732f492f343146414d38547831384c2e5f53583436365f2e6a7067" width = "100px" height= "50px"/>|Monthly meeting and monitor our progress|