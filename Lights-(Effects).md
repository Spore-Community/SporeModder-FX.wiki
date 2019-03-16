The `light` component, as its name says, it is used to emit light. It is never used in the game.

## Attributes

<pre>type <i>lightType</i></pre>
The type of light emission.
 - `lightType`: one of the values of the following enumeration:
    * `ambient`
    * `dir` or `directional`
    * `point`
    * `spot`
    * `area`

***

<pre>life <i>lifeTime</i> -single -loop <i>loopTimes</i> -sustain <i>loopTimes</i></pre>
Used to define the life time, in seconds, of the light; once this time is over the component will die. 
The options `single`, `loop` and `sustain` are mutually exclusive, meaning you can only have one at a time:
 * `single`: The light only appears once, and when the lifetime is over it dies.
 * `loop`: The light reappears the specified number of times.
 * `sustain`
The value types are:
 - `lifeTime`: a float number, in seconds.
 - `loopTimes`: an integer number.

***

<pre>color <i>values...</i></pre>
The color of the emitted light. This field is **animatable**, so multiple colors can be specified to change the color over the lifetime of the light.
 - `values`: one or more [colors](https://github.com/Emd4600/SporeModder-FX/wiki/ArgScript-Colors), separated by spaces.

***

<pre>size <i>values...</i></pre>
The size of the light, with the default value being 1. This field is **animatable**, so multiple values can be specified to change the size over the lifetime of the light. This attribute is exclusive with `spotWidth`, you can only have one of them.
 - `values`: one or more float numbers, separated by spaces.

<pre>spotWidth <i>values...</i> -penumbra <i>spotWidthPenumbra</i></pre>
Same as `size`, but you can specify the penumbra value as well.
 - `values`: one or more float numbers, separated by spaces.
 - `spotWidthPenumbra`: a float number.

***

<pre>flags <i>bitFlags</i></pre>
Some flags that define certain properties (each bit is a different value), its usage is unknown.
 - `bitFlags`: an integer number.

## Examples

```
light lightEffect
	color (1, 0, 0) (1, 0.4, 0)
	size 3 2 3
	life 15 -single
	type spot
	spotWidth 2.5
end
```