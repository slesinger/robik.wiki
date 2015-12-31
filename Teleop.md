# Interactive Console
Run ```rs``` alias or ```rosrun robik robik_shell.py```  
Type ```help``` for more info.

# Wiimote Control
![](http://img.clubic.com/00493370-photo-bouton-wiimote.jpg)  

```home``` enter menu  
```up``` move base forward  
```down``` move base backward  
```left``` sideways movement left  
```right``` sideways movement left  
```minus``` rotate base left   
```plus``` rotate base right  
```one``` lift torso up  
```two``` bring torso down  
```A``` move head instead of base  
```B``` run base faster  

### Menu
```up``` previous command  
```down``` next command  
```left``` escape to higher level menu or escape menu  
```right``` enter  

# Pairing Wiimote
[Pairing PR2 PS3 joystick](http://wiki.ros.org/pr2_teleop/Tutorials/Pairing%20a%20New%20PS3%20Joystick%20with%20the%20PR2)  

# Subscriptions
```/wiimote/state/buttons[]
/wiimote/state/linear_acceleration_zeroed
/wiimote/state/ir_tracking
/joy/axes[]  (roll,pitch state)
```