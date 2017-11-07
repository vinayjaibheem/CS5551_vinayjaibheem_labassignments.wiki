**Question**
1)	Create a rest application and deploy it on smart watch emulator.
2)	Create a NodeJS mash up application and deploy on any of the available public cloud platforms like Heroku, AWS, Google Cloud Platform or Microsoft Azure also share the link in the wiki page.

**Application**

I have used WorldTides API for my android wear task, which lets you to retrieve tidal information for any location in the world.

Below is the home page of my android wear application

![Home](https://github.com/vinayjaibheem/CS5551_vinayjaibheem_labassignments/blob/master/Lab%2010%20Assignment/Documentation/Capture.JPG)

User should click the get tide button in order to get the tide details.

![Main](https://github.com/vinayjaibheem/CS5551_vinayjaibheem_labassignments/blob/master/Lab%2010%20Assignment/Documentation/2.JPG)

After clicking the get tide button, app displays the tide information for the respective location.

**Heroku Deployment**

We follow some steps for deploying the NodeJS Application to Heroku. The steps are:

* git init
* git add .
* heroku login
* heroku commit -m "Initting"
* heroku create
* git push master

Deployed my application on Heroku using specified commands.

![Deployed](https://github.com/vinayjaibheem/CS5551_vinayjaibheem_labassignments/blob/master/Lab%2010%20Assignment/Documentation/4.JPG)

![Deployed](https://github.com/vinayjaibheem/CS5551_vinayjaibheem_labassignments/blob/master/Lab%2010%20Assignment/Documentation/5.JPG)

Above screen shots shows that the deployment is successful.

![Heroku](https://github.com/vinayjaibheem/CS5551_vinayjaibheem_labassignments/blob/master/Lab%2010%20Assignment/Documentation/6.JPG)

These are my projects which are present in my Heroku account.

Finally, my application is run using Heroku server.

![Final](https://github.com/vinayjaibheem/CS5551_vinayjaibheem_labassignments/blob/master/Lab%2010%20Assignment/Documentation/heroku.JPG)
