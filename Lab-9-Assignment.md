**Question**

1. Create REST services for CRUD operation in MongoDB for any oneof the below mentioned usecases:
i) Use YELP node js API to fetch the review/restaurant/business data from YELP.Yelp API forNode.js(https://github.com/olalonde/node-yelp)
ii) Use Four Square Api for getting the venues of particular location.
2. Use this REST services and create Web Application which should have following features:
*  Page display the details according to selected use case
*  Provide options for update or delete data

**Application**

I have used the google places api to get the nearby restaurants and inserted the required attributes like name, address, rating and vicinity into the database. I have performed the CRUD operations on the data inserted in the mongoDB which include inserting the data, deleting the data, updating the data and retrieve the data.

Below is the Home page of my web application

![home](https://github.com/vinayjaibheem/CS5551_vinayjaibheem_labassignments/blob/master/Lab%209%20Assignment/Documentaion/1.JPG)

In this page I have displayed details of restaurants

Below is the image for the data before deletion
![del](https://github.com/vinayjaibheem/CS5551_vinayjaibheem_labassignments/blob/master/Lab%209%20Assignment/Documentaion/2.JPG)

![delete](https://github.com/vinayjaibheem/CS5551_vinayjaibheem_labassignments/blob/master/Lab%209%20Assignment/Documentaion/3.JPG)
Here the delete is performed based on the MongoDB id. The above picture depicts the deletion of the record in respect to the MongoDB id entered

**MongoDB**

![db](https://github.com/vinayjaibheem/CS5551_vinayjaibheem_labassignments/blob/master/Lab%209%20Assignment/Documentaion/4.jpg)

Here we can see the data stored in MongoDB