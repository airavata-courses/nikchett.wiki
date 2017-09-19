The assignment has the following components -

1. Communication between the gateway and micro services is through Rabbitmq.
2. The services which includes the ui, gateway and micro services are dockerized and deployed on JetStream.
3. The build and deployment on the JetStream is automated using Jenkins.

URL : [http://129.114.104.31:3002/](http://129.114.104.31:3002/) - Test the website.

Set up -> 

The project contains different branches for different components as follows

1. */ui - Jenkins project ui on http://129.114.104.31:8080/
2. */microservice - Jenkins project nodeapi on http://129.114.104.62:8080/
3. */microservice1 - Jenkins project pythonapi on http://129.114.104.62:8080/
4. */gateway -  Jenkins project gateway on http://129.114.104.62:8080/

Local set up testing --

1.  $ docker run -d --hostname my-rabbit --name hey-rabbit -p 15673:15672 -p 5672:5672 rabbitmq:3-management

2. For ui 
- $ docker pull  nikchett/ui
-$ docker run -d -p  3002:3002 nikchett/ui

3. For gateway 
- $ docker pull nikchett/gateway2
- $ docker run -p 3000:3000 --link hey-rabbit:rabbithost nikchett/gateway2

4. For microservice1 
- $ docker pull nikchett/nodeapi2
- $ docker run -p 3001:3001 --link hey-rabbit:rabbithost nikchett/nodeapi2

5. For microservice2
- $ docker pull nikchett/msflask
- $ docker run -p 5000:5000 --link hey-rabbit:rabbithost nikchett/msflask
       
Issues faced:
When trying to redeploy a docker image using the jenkins, the build fails with the port already in use error. Will try to resolve this asap. 


