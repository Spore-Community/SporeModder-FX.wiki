The `decal` component is used to paint a texture into the planet terrian. Therefore, this component can only be used within a planet.

In the adventure editor, they are often called "plazas".

## Attributes

<pre>color <i>values...</i></pre>
The color applied to the decal, sort of a "tint". This field is **animatable**, so multiple colors can be specified to change the color over the lifetime of the decal.
 - `values`: one or more [https://github.com/Emd4600/SporeModder-FX/wiki/ArgScript-Colors](colors), separated by spaces.

***

<pre>alpha <i>values...</i> -vary <i>varyValue</i></pre>
The opacity of the decal, with 1.0 being opaque and 0.0 transparent. When a decal had transparency, it's texture is blended with the terrain below. This field is **animatable**, so multiple values can be specified to change the opacity over the lifetime of the decal. Furthermore, the `vary` option allows you to give some variety to the alpha values.
 - `values`: one or more float numbers, separated by spaces
 - `varyValue`: one float number.

***

<pre>size <i>values...</i> -vary <i>varyValue</i></pre>
The scale of the decal, with the default value being 1. This field is **animatable**, so multiple values can be specified to change the size over the lifetime of the decal. Furthermore, the `vary` option allows you to give some variety to the size values.
 - `values`: one or more float numbers, separated by spaces
 - `varyValue`: one float number.

***

<pre>rotate <i>values...</i> -vary <i>varyValue</i></pre>
The rotation applied to the decal, with 0 being no rotation and 1.0 being a complete rotation (so equivalent to 0). This field is **animatable**, so multiple values can be specified to change the rotation over the lifetime of the decal. Furthermore, the `vary` option allows you to give some variety to the rotation values.
 - `values`: one or more float numbers, separated by spaces
 - `varyValue`: one float number.

***

<pre>life <i>value</i></pre>
The lifetime of the decal, in seconds. Unlike particles, decals do not disappear when their lifetime is over; therefore, this is just used to calculate animated attributes. When the lifetime is over, it just starts again. 
 - `value`: a float number.

***

<pre>field_8 <i>value</i></pre>
Unknown usage. 
 - `value` is an integer.

***

<pre>field_C <i>value</i></pre>
Unknown usage. 
 - `value` is an 8-bit inteeger


***

<pre>field_D <i>value</i></pre>
Unknown usage. 
 - `value` is an 8-bit 7inteeger