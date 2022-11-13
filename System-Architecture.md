##   High Level Outline

We decided upon a 3-tier architectural style with closed layers. This made the most sense, as it fits with the business rules; given requirements and allows us to easily make changes to the individual components later on in the development cycles of future sprints if need be. Some more precise reasons why we picked this architectural style include:

We had an idea of what server we would be using for the software to be and knew that it would provide greater scalability; security and maintenance.

Due to the separation of concerns into three layers, we could allocate members to primarily focus on separate aspects of the software solution. This reduces the number of people assigned to a more significant overall task and thus reduces confusion and communication problems between members.

It will be easier to maintain; upgrade and test due to the separate layers.

There are a few layers. This reduces the complexity and reduces the chances of the system drifting into a monolithic system.

As the layers are closed, a significant amount of processing must be done at each layer which prevents the formation of an architectural sinkhole.

Our 3-Tier Client-Server Architectural Style can be described as follows:

Presentation layer: This will be used to handle the user interface and will be rendered on the user’s browser. The languages that will be used to accomplish this task are: XML and Java

Application layer: This will be used to handle the logic of the system and make network requests. The languages that would be used to accomplish this task are Java and PHP and we'll make use of the OkHttp package in Java for the requests.

Database layer: This will handle the storage and retrieval of the data from a database. The Database Management Service that we decided to use is AWS RDS. We'll be using MySQL to query the database.



# Some 4+1 Architecture Diagrams
***

## Scenarios: Use Case Diagram
![UseCaseDiagram](https://user-images.githubusercontent.com/111632162/188919575-fd6729de-a0a7-4b9a-ba73-d9dfa46e5c4e.png)

## Physical View: Deployment Diagram
![Screenshot (25)](https://user-images.githubusercontent.com/111632162/188931245-148efaf7-8583-40a7-af36-806f040428ee.png)

## Process View: Activity Diagram
![image](https://user-images.githubusercontent.com/78669694/192515704-fd166034-bf7b-4143-9749-0797b47037ce.png)
## Process View: Sequence Diagrams
![DraftSequence1](https://user-images.githubusercontent.com/111632162/201518448-671cba88-9313-4918-b549-6634ed7b0ad8.png)
![DraftSequence3](https://user-images.githubusercontent.com/111632162/201518450-95de7cef-92ac-47d5-899a-76d0c899090d.png)
![DraftSequence2](https://user-images.githubusercontent.com/111632162/201518451-09e51680-8381-4f84-968b-aaad658b3315.png)


## Logical View: State Diagrams
![image](https://user-images.githubusercontent.com/78669694/192515758-8be60ae7-d241-4568-80ea-b4792037e121.png)
Logical View: Class Diagram
![ClassDiagram1](https://user-images.githubusercontent.com/111632162/195640186-ab576f03-c301-457c-a164-1c3a9237c6df.png)


## Development View: Component Diagram

![image](https://user-images.githubusercontent.com/78669694/192576574-71143c1f-4d83-4f37-9e86-3a524f23496a.png)




