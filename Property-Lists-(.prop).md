Property lists are the most common file in Spore. They are used to describe properties and configurations of basically everything in the game: from spices to spacetools, parts, difficulty configuration, etc. Most mods require modifying these files.


## Property Types


* **bool**: A boolean value, either `true` or `false`

* **int32**: An integer value, so a number with no decimals. The number is a 32-bit signed integer, which means that it can go from `-2147483648` to `2147483647`; you can also put the value in hexadecimal, such as `0x04Ad7f3`. Sometimes these properties are used as IDs; you can get the ID of a name using `hash()`, such as `hash(cylinder)`

* **uint32**: Same as `int32`, but this one is unsigned, so it can go from `0` to `4294967295`

* **float**: A floating point number, also known as real numbers: basically a number with decimals, such as `1.4`

* **key**: Used to reference a file or resource. It has three elements: a group ID (the folder name), an instance ID (the file name, without the extension), and a type ID (the extension). They are formatted like `group!instance.type`. For example: `creature_parts~!ce_grasper_radial_03.prop`

* **vector2**: Two float numbers, inside parenthesis and separated by commas. For example, `(0, 3.25)`

* **vector3**: Three float numbers, inside parenthesis and separated by commas. For example, `(0, 3.25, 1.0)`

* **colorRGB**: Same as `vector3`, but this represents a color: the values are the red, green and blue channels respectively. Values usually range from 0 to 1. For example, the green color is `(0, 1.0, 0)`

* **vector4**: Four float numbers, inside parenthesis and separated by commas. For example, `(0, 3.25, 1.0, -25.3)`

* **colorRGB**: Same as `vector4`, but this represents a color with transparency: the values are the red, green, blue and alpha channels respectively. Values usually range from 0 to 1. For example, an opaque green color is `(0, 1.0, 0, 1.0)`
