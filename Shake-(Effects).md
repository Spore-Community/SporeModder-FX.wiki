The `shake` component. 


## Attributes

<pre>length <i>lifeTime</i> -fade <i>fadeTime</i></pre>
Used to define the life time of the shake effect.
 - `lifeTime`: a float number.
 - `fadeTime`: a float number.

***

<pre>amplitude <i>values...</i></pre>
This field is **animatable**, so multiple values can be specified to change the amplitude over the lifetime of the effect.
 - `values`: one or more float numbers, separated by spaces.

***

<pre>frequency <i>values...</i></pre>
This field is **animatable**, so multiple values can be specified to change the frequency over the lifetime of the effect.
 - `value`: one or more float numbers, separated by spaces.

***

<pre>shakeAspect <i>value</i></pre>
The aspect ratio. 1.0 (default) respects the current ratio; other values are used to amplify the height of the shake.
 - `value`: a float number.

***

<pre>table <i>value</i></pre>
 - `value`: a value of the following enumeration:
     * `random`
     * `sineY`

***

<pre>falloff <i>value</i></pre>
 - `value`: a float number.

***

<pre>flags <i>value</i></pre>
Some flags that define certain properties (each bit is a different value), its usage is unknown.
 - `value`: an integer number.

## Examples

```
shake shake-0
	length 0.25 -fade 0.25
	amplitude 3
	frequency 16
	table random
	falloff 0
end
```