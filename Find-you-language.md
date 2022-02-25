# The Idea: 
Basically the idea started that _**We**_ wanted to create an interactive web-app that can show a proper comaprison of the most popular programming languages within the years, and also can render nice on all platform using React js and node js.

# We: 
Myself [@eomar21](https://github.com/eomar21) working on the web app part, [@nmegrant](https://github.com/nmegrant), 
[@srikar0202](https://github.com/srikar0202) and [@candefunesm](https://github.com/candefunesm) all working on data science part.

# How it evolved: 
later after making a prototype that looked like this https://ams-group08.github.io/find-your-language/, as bad as it looks, it took time to understand the dynamics of react js, this instance is running on github pages which is for free.
Things started to evolve and I wanted to use a framework that can be scalable and robust at the same time, so basically I moved to .net core6 instead of node js and the final product looked like this http://justwhocares.com/

# The final product : 
Is made by react js and we wanted to make the app as interactive as possible, so we added dark mode and light mode options, made sure using bootsrap5 to  make the rendering on the phones as good as on computers, we wanted the app to render the graphs nicely.

![image](https://user-images.githubusercontent.com/25548321/155734556-5fc4f0c9-0a26-4488-8777-bebfc34ffed4.png)
![image](https://user-images.githubusercontent.com/25548321/155734604-12c9debb-6af1-4ca8-8b3a-87a2d3892815.png)


# How it was done : 
### Front-end :  ReactJs
Nothing unusual, utilized few npm packages for interactivity, bootstrap, so nothing fancy.
### Back-end :  dotnet core
in addition that the back end provides all the graph data that needs to be consumed by the front-end, I created swagger page to also aid during testing phase and also to provide proper documentation incase of scaling or reuse of this backend with a different webapp 

here is an example of the swagger page : 
![image](https://user-images.githubusercontent.com/25548321/155735585-a583e7e1-ba53-40a7-891a-0ff2606ae666.png)
![image](https://user-images.githubusercontent.com/25548321/155735598-5ca89cb1-3b6d-42ad-ba8b-b0ec5932b068.png)

### The Docker Part:
I used docker compose to host the back end on its separate container and the front end on its own container then connected these containers together using port 8080.
so to run the whole thing, you will only need to run 
`docker-compose -p 80:80 up`

### The hosting part:
I hosted the web app on two hosting environments, firs I started with Azure web services and it was working as expected, very easy to use and easy to publish as well. https://azure.microsoft.com/en-us/

Then I wanted to take it to the next level :) , so also hosted the environment at aws LightSail https://aws.amazon.com/lightsail/ , it was not easy to get it going as you need to do everything on your own from console line, so basically I used an ubuntu 20.04 instance and made the complete setup on it.
and this is where the current instance is running from.
then I had a domain not in use http://justwhocares.com/ hence came the name ( cheapest domain as possible :) ) so used https://aws.amazon.com/route53/ to basically to connect the instance to the domain.


# Performance of the app : 

As the app is running in aws on a very low spec instance ( to be cost efficient), the performance and resource needed by the app was being a factor to monitor over time.
so this the instance specs : 

![image](https://user-images.githubusercontent.com/25548321/155742773-d0827b79-3759-48b4-b526-d56ebc36df1c.png)

and this is the app performance over time:
 
![image](https://user-images.githubusercontent.com/25548321/155742743-30a0222d-5211-44bc-b71e-4675e11859e3.png)



