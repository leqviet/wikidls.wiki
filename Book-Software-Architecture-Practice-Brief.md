https://medium.com/educative/software-architecture-diagramming-and-patterns-7d38999e7a12

What are these early design decisions embodied by software architecture? 
Consider:

1. Will the system run on one processor or be distributed across multiple 
processors?
2.  Will the software be layered? If so, how many layers will there be? What 
will each one do?
3. Will components communicate synchronously or asynchronously? Will 
they interact by transferring control or data or both?
4. Will the system depend on specific features of the operating system or 
hardware? 
5. Will the information that flows through the system be encrypted or not?
6. What operating system will we use?
7. What communication protocol will we choose?

Another book Software Architecture Hard Park :
One distinguishing factor about the shared service technique is that the shared code must be in the form of composition, not inheritance. While there is a lot of debate about the use of composition over inheritance from a source code design standpoint (see the Thoughtworks article [“Composition vs. Inheritance: How to Choose”](https://oreil.ly/LMmZH) and Martin Fowler’s article [“Designed Inheritance”](https://oreil.ly/bW8CH)), architecturally composition versus inheritance matters when choosing a code-reuse technique, particularly with the shared services technique. 

![image](https://user-images.githubusercontent.com/7866857/191869621-e40c315b-737c-40f5-946e-516255e84e64.png)
Figure 2-13. The dimensions of dynamic quantum coupling

![image](https://user-images.githubusercontent.com/7866857/191869757-07754255-d88b-4d2e-a02d-5371300d7a75.png)
![image](https://user-images.githubusercontent.com/7866857/191869851-115fb686-bd4b-483c-b474-9e465b63cea4.png)

![sahp_0309](https://user-images.githubusercontent.com/7866857/192315541-05ec8ce7-d145-48d8-b8cf-c584be53bb39.png)

Step to follow break the monolithic application to microservice
1. identify the size component pattern
2. gather domain component pattern
3. flattern component pattern 
4. determine component dependency pattern 
5. create component domain pattern
6. create domain service pattern


![image](https://user-images.githubusercontent.com/7866857/192489716-2559162a-1dfb-40f1-b7ab-d0b4a489a821.png)

 The Hexagonal pattern separated domain logic from technical coupling
![sahp_0812](https://user-images.githubusercontent.com/7866857/193731432-66c86119-8158-43e8-a932-a8b7fd96c766.png)

Figure 8-15. A service mesh is an operational link among services

![sahp_0815](https://user-images.githubusercontent.com/7866857/193732813-6d74783d-4732-4811-a277-60360a6527b3.png)

![sahp_0901](https://user-images.githubusercontent.com/7866857/193948373-706222f6-1909-4d0e-b359-a2fb07a818b4.png)

Figure 9-3. Common ownership uses a dedicated service owner
![sahp_0903](https://user-images.githubusercontent.com/7866857/193948363-c68ccc7e-82f2-4a99-b0bb-090bba5cc8dd.png)





