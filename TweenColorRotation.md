# About
Tween Color Rotation rotates the given colour through 'YIQ' colour space to retain luminosity of colours and values as they are adjusted

See page : [[Common Settings]]

# Parameters

### Use Material

Set the colour on a material, or instead assign to color property if available.

### Material Property

name of the material property to set. 

Should be the name of a Color property on a material. (usually *_Color*)

If using * Set Matrix * and supplied Shader, use "_MatrixYIQ" as the property name

### Don't Instance Material

typical behaviour is to make an instance of the material to adjust with this tween that is then assigned to the applicable renderer. If multiple tweens are doing this, then the materials may not be assigned to the renderer.

### Force Set Material

if force set material is active, tween will act on material directly. Otherwise will work on renderer.sharedMaterial

### Colour Space

YIQ Colour Space will affect Hue Saturation and Value.

Saturation only is a cheaper operation if you only want that.

YUV BlendExperiment uses YUV space, [Wikipedia Link](https://en.wikipedia.org/wiki/YUV) 

### HSV Values

Values with hue rotation (0-360 degrees) Saturation 0-1 and Value 0-1.

Saturation and Value do work outside the 0-1 range.

### Set Matrix

Send the materix to the shader to do the rotation there. Usefull if wanting to apply to the colours on a texture.
