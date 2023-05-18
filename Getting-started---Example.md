# Example
Lets showcase some simple example by adding ball to game.
As engine has been build using ECS as core, if you are not familiar with ECS, its strongly suggested to get basics : https://youtu.be/2rW7ALyHaas

## Add ball to game

So, what is the ball? Its a moving entity, ball shaped, that should bounce of screen edges.
Lets break it down to ECS level:
Entity = Ball
Components = Mover component, Sprite component (visual), Transform (position), Ball (as its ball)
System = BallController

1) Start from omponents
Lets add BallComponent as thats the one we currently missing here:
![image](https://github.com/Isa1997/DeMage-Engine-practiceVersion/assets/30319996/2fb571c9-0396-4ce6-8f98-921b935e43f1)


We will use it to simply identify entity as Ball.

2) Create entity
![image](https://github.com/Isa1997/DeMage-Engine-practiceVersion/assets/30319996/be6569fd-906a-4f76-b76c-39dfc137f467)

3) Add Controller
In controller we simply get our ball and update speed
 
![image](https://github.com/Isa1997/DeMage-Engine-practiceVersion/assets/30319996/d08c5ca0-3989-4b78-a175-b174ff6863fd)

4) Create controller and set update
![image](https://github.com/Isa1997/DeMage-Engine-practiceVersion/assets/30319996/f7851818-43e5-468a-af02-04e450e5989b)

Congrats, here your first moving entity 🥳  

Full Code example can be found on ball-example branch