## 1. Player
The player follows the usual 2D platforming mechanics; left and right movement along with a jump. Wall jumping mechanics have been implemented.
### 1.1 Horizontal Movement
Takes either keyboard movement (A or D) or controller input (left analogue stick) and uses rigidbody function addForce() to make the player move. The intention of using addForce() is so the player gets a sense of build up and easing of momentum. Another reason is so that there is a direct measurement of physics which can be used to 'calculate' what forces to enact on the bowl.
### 1.2 Jump
Jumping takes in either space bar or controller input 'A' (or 'X' on Dualshock controllers) to apply addForce() on the vertical axis of the player making them jump. It uses raycasting to detect whether the player is on the ground or not.
#### 1.2.1 Raycasting
A ray is cast on the vertical axis of the player pointing down. If that ray does not collide with anything on the platform layer it will set 'onGround' to false meaning jump inputs will not be processed.

## 2. Plate/Bowl