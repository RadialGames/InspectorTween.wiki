# About
Tween Rotation will rotate an object over time

All tween classes use the same set of common settings.

See page : [[Common Settings]]

# Parameters

## Rotation Type
### Euler
Will interpolate the values in Angles over the time of the tween. 
This will convert from Euler to Quaternion every step of the tween (Vector3.Lerp). 
This is useful if for example you want to set the inputs from -180 degrees to +180 degrees which are equivalent in Quaternions. 

### Lerp
Will interpolate with [Quaternion.Lerp](https://docs.unity3d.com/ScriptReference/Quaternion.Lerp.html) between values converted to Quaternion equivalents
If you intent to rotate over 360 degrees you will need to add midpoint steps.

### Slerp
Will interpolate with [Quaternion.Slerp](https://docs.unity3d.com/ScriptReference/Quaternion.Slerp.html) between values converted to Quaternion equivalents
If you intent to rotate over 360 degrees you will need to add midpoint steps.

## Move Rotations

Rotation per Axis in local space
Rotations are evenly distributed over the vertical axis of Interpolation.