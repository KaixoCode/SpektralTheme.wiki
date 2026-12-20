# Spektral Theme

This repository explains how to modify the theme of Spektral. The theming system is quite complex, but very powerful. You can change pretty much everything about how the UI is drawn.

Spektral's theme is defined with JSON files, you can find the complete clean and classic theme in the `clean`/`classic` folder of this repository. The default themes are written in [HJSON](https://hjson.github.io/), which is a more human readable version of JSON. Use the `theme.schema.json` for all the allowed fields, or use the [reference](#spektral-theme-structure) below.

## Table of content

- [How to use this reference](#how-to-use-this-reference)
- [Shared conventions](#shared-conventions)
  - [Inheritance with `extends`](#inheritance-with-extends)
  - [Theme variables](#theme-variables)
  - [State-linked properties](#state-linked-properties)
  - [Transitions and curves](#transitions-and-curves)
- [Reusable value types](#reusable-value-types)
  - [`Value`](#value)
  - [`Point`](#point)
  - [`Rect`](#rect)
  - [`Size Point`](#size-point)
  - [State-linked alignment](#state-linked-alignment)
  - [State-linked boolean](#state-linked-boolean)
  - [State-linked number](#state-linked-number)
- [Colors, gradients, and brushes](#colors-gradients-and-brushes)
  - [`Color`](#color)
  - [`Gradient`](#gradient)
  - [`Brush`](#brush)
- [Fonts](#fonts)
  - [`Font`](#font)
- [Drawable elements](#drawable-elements)
  - [`Drawable`](#drawable)
  - [Drawable layers and composition](#drawable-layers-and-composition)
  - [Conditional and linked layers](#conditional-and-linked-layers)
  - [Rectangle shapes](#rectangle-shapes)
  - [Images](#images)
  - [Text](#text)
  - [Animations](#animations)
- [Text areas](#text-areas)
- [Spektral theme structure](#spektral-theme-structure)

## How to use this reference

Spektral's theme is divided into a couple different theme elements. A theme element is a description of a visual property or drawable structure used by Spektral. Depending on its type, it may represent a color, font, rectangle, image, text object, animation, or composition of multiple layers.

When modifying an existing theme:

1. **Locate the relevant part of the theme definition.** Find the component or visual region whose appearance you want to change. You can find the full theme structure in `theme.schema.json`, or use the [reference](#spektral-theme-structure) in this document.
2. **Identify the element type used there.** Determine whether the value is a [Color](#color), [Brush](#brush), [Font](#font), [Drawable](#drawable), or another documented type.
3. **Look up its fields and accepted data shapes.** The relevant section explains what each property means and which forms are supported.
4. **Trace nested or referenced elements.** A drawable may contain layers, shapes, images, text, or other drawables. Follow the links in this reference to understand each part.
6. **Test the result in Spektral.** Open the theme in Spektral by going to the settings tab, and locating the "Theme" section. Clicking on "Theme" will open a file browser, choose the main `theme.json` file. After making a change, click 'Reload Theme'.
7. **Compile the theme to a single file.** You can compile the entire folder of files into a single json file using this utility: https://kaixo.store/compile-theme

### Example

Here's a step by step example how to change an existing theme. Let's imagine you want to change the font of Spektral:

1. First, download the `clean` or `classic` folder, depending on which theme you want to start from.
2. Locate the thing you want to change, in this case you can easily just swap out `font.ttf`. And you might want to change the font size in `components/font.json` as well.
3. Open Spektral and go to the settings tab, here you can load the main `theme.json` to check that it works.
4. When you're satisfied with your updated theme, you can compile it down to a single json file, making it easier to share around: https://kaixo.store/compile-theme


## **Shared conventions**

### **Theme variables**

Many objects allow extra properties whose names begin with `$`. These can be used as variable-style entries in the theme format. These variables can be defined anywhere in the theme, and are available inside the defined scope. If a nested scope defines the same variable as a higher scope, it overwrites the value only for the nested scopes. This works similar to many programming languages that have scoped variables.

When a theme is loaded, in any place where a variable is used as a value, they are substitutes for their definition. 
This pretty much acts like text substitution, and you can do it with any size JSON object, which is great for reusable objects and components. For example, a theme might define a shared accent variable:

```json
{
  "$accent": "#6C8CFF"
}
```

A color or brush field may then refer to a variable if the consuming theme system supports that convention:

```json
{
  "rect": {
    "fill": "$accent"
  }
}
```

When a theme is loaded, this will literally evaluate to:
```json
{
  "rect": {
    "fill": "#6C8CFF"
  }
}
```


This variable substitution also works inside strings:
```json
{
  "$some-value": 128,
  "some-expression": "1 + $some-value"
}
```

Which will literally evaluate to:

```json
{
  "some-expression": "1 + 128"
}
```


You can define global variables in the global `variables` member:
```json
{
  "theme-name": "My Theme",
  "variables": {
    "$main-color": [123, 233, 32],
    "$accent-color": [255, 233, 32]
  }

  ...
}
```

### **Expressions**

Many components have access to runtime variables. For example, a knob might have access to a `$value` variable. In order to use these runtime variables, many theme elements allow both a number, or a string as their value. In this string you can write any expression, using any of the available runtime variables.

For example:
```json
{
  "fill": ["sin(2 * pi * $value) * 255", 0, 0]
}
```

All the available built-in functions: `floor` `trunc` `ceil` `round` `abs` `sqrt` `sin` `cos` `log` `exp` `min` `fmod` `max` `pow` `clamp`.

All the available built-in constants: `e` `log2e` `log10e` `pi` `inv_pi` `inv_sqrtpi` `ln2` `ln10` `sqrt2` `sqrt3` `inv_sqrt3` `egamma` `phi` 


You can also define custom functions in the global `functions` member:
```json
{
  "theme-name": "My Theme",
  "functions": {
    "$myfun": "$0 + sin($1)",
    "$myfun2": ["$0 * 255", "$1 * 255", "$2 * 255"]
  }

  ...

  "field": {
    "rect": {
      "x": "$myfun(1, 2)",
      "fill": "$myfun2(1, 0.4, 0.2)"
    }
  }
}
```


### **Inheritance with** `extends`

Many theme objects accept an `extends` property. It indicates that an element is intended to extend another element in the theme system. This can either reference a variable, or another file, with a path relative to the main theme.json. You can extend multiple files or variables by using an array of strings instead. 

For example:

```json
{
  "extends": "components/button.json",
  "rect": {
    "fill": "#315C9B"
  }
}
```

```json
{
  "extends": ["components/button.json", "other-file.json"],
  "rect": {
    "fill": "#315C9B"
  }
}
```

Do note that variables are not included in extends. If a variable is defined inside the extended object, it cannot be referenced inside the object that extends it. For example:

```json
// colors.json:
{
  "$color": "#123456"
}

// button.json:
{
  "extends": "colors.json",
  "rect": {
    "fill": "$color" // Does not work!
  }
}
```


### **State-linked properties**

A state-linked property lets an element provide a default value and alternative values for interaction or control states. The schema recognizes these state prefixes:

| State key  | Common UI situation                     |
| ---------- | --------------------------------------- |
| `hovering` | The pointer is over an element          |
| `pressed`  | The element is being pressed            |
| `selected` | The element is selected                 |
| `enabled`  | The element is enabled                  |
| `disabled` | The element is disabled                 |
| `focused`  | The element has keyboard or input focus |

A general example:

```json
{
  "value": 1,
  "hovering": 1.05,
  "pressed": 0.95,
  "disabled": 0.5,
  "hovering-pressed": 0.2
}
```

You can use any combination of state keys inside the json key, and it will match if all of those states are active. States defined lower down in the object get higher precedence. So in the example above, if both `hovering` and `pressed` are active, the value for `pressed` is used, because it was defined below `hovering`.

State-linked objects are available for several types, including `Value`, `Point`, `Rect`, `Color`, `Font`, state-linked alignment, state-linked booleans, and state-linked numbers.

### **Transitions and curves**

Some animatable object forms accept:

- `transition`: a number or string
- `curve`: a string

These fields can be used alongside a base `value` and state overrides. The transition is the time in milliseconds. This transition time applies to any change in value for this animated object. So this can apply to state-specific values, but also values dependent on variables. The curve defines the animation, by default this is a simple linear animation from the start value to the destination value. Curve can either be one of the pre-defined animation curves, or an expression taking 1 argument `$0` in the range 0 to 1.

Pre-defined animation curve types: `ease-in` `ease-out` `ease-in-out` `ease` `ease-in-sine` `ease-out-sine` `ease-in-out-sine` `ease-in-quad` `ease-out-quad` `ease-in-out-quad` `ease-in-cubic` `ease-out-cubic` `ease-in-out-cubic` `ease-in-quart` `ease-out-quart` `ease-in-out-quart` `ease-in-quint` `ease-out-quint` `ease-in-out-quint` `ease-in-expo` `ease-out-expo` `ease-in-out-expo` `ease-in-circ` `ease-out-circ` `ease-in-out-circ` `ease-in-back` `ease-out-back` `ease-in-out-back` `ease-in-elastic` `ease-out-elastic` `ease-in-out-elastic`

See https://easings.net/ for the definitions of each.

Example:

```json
{
  "value": 8,
  "hovering": 12,
  "transition": 180,
  "curve": "ease-out"
}
```

```json
{
  "value": 8,
  "hovering": 12,
  "transition": 180,
  "curve": "sin(0.5 * pi * $0)"
}
```


## **Reusable value types**

These small types appear throughout the theme format. Understanding them makes the larger drawable definitions easier to read.

### `Value`

A `Value` represents one animatable value. It is used for properties such as width, height, opacity, border radius, stroke weight, offsets, and other single numeric values.

**Accepted forms:**

- A number
- An expression
- An object containing `value`, `transition`, `curve`, state overrides, or `$`-prefixed entries

Simple number:

```json
12
```

Expression:

```json
"$value * 2"
```

Object with a base value and a hover override:

```json
{
  "value": 12,
  "hovering": 16
}
```

Object with transition metadata:

```json
{
  "value": 12,
  "hovering": 16,
  "transition": 180,
  "curve": "ease-out"
}
```

### `Point`

A `Point` is a pair of values. It is commonly used for x/y positions, offsets, translations, or other two-dimensional settings.

**Accepted forms:**

- A two-item array
- An object with `x` and `y`
- An object with `value`, state overrides, and optional transition metadata

Compact form:

```json
[12, 24]
```

Named-coordinate form:

```json
{
  "x": 12,
  "y": 24
}
```

State-linked form:

```json
{
  "value": [12, 24],
  "hovering": [14, 24],
  "pressed": [12, 26]
}
```

Animated object form:

```json
{
  "x": 12,
  "y": 24,
  "transition": 180,
  "curve": "ease-out"
}
```

### `Rect`

A `Rect` describes four values for a rectangular area. It can be represented as a four-item array or as an object with position and size fields.

**Accepted forms:**

- A four-item array
- An object with `position` and `size`
- An object with `x`, `y`, `width`, and `height`
- An object with a `value`, state overrides, and optional transition metadata

Compact form:

```json
[0, 0, 160, 48]
```

This is a four-value rectangle representation.

Named form:

```json
{
  "x": 0,
  "y": 0,
  "width": 160,
  "height": 48
}
```

Position-and-size form:

```json
{
  "position": [0, 0],
  "size": [160, 48]
}
```

State-linked form:

```json
{
  "value": [0, 0, 160, 48],
  "hovering": [0, 0, 164, 50]
}
```

### `Size Point`

A `Size Point` is a pair representing width and height. It is similar in shape to a `Point`, but its object form uses `width` and `height` instead of `x` and `y`.

**Accepted forms:**

- A two-item array
- An object with `width` and `height`
- An object with `value`, state overrides, and optional transition metadata

Compact form:

```json
[160, 48]
```

Named form:

```json
{
  "width": 160,
  "height": 48
}
```

State-linked form:

```json
{
  "value": [160, 48],
  "hovering": [168, 52]
}
```

### **State-linked alignment**

Alignment can be a plain string or an object that provides a base value and state-specific overrides.

All alignment values: `left` `right` `top` `bottom` `top-left` `top-right` `top-center` `center-left` `center-right` `center` `bottom-left` `bottom-right` `bottom-center`

Simple examples:

```json
"center"
```

```json
"bottom-right"
```

State-linked example:

```json
{
  "value": "center",
  "hovering": "top-center"
}
```

### **State-linked boolean**

A state-linked boolean is used for settings that are essentially on/off. The schema accepts a boolean, an expression, or an object with a `value` and state-specific overrides.

Simple boolean:

```json
true
```

Another simple value:

```json
false
```

Object form:

```json
{
  "value": true,
  "disabled": false
}
```

### **State-linked number**

A state-linked number is used for numeric settings that may change depending on state. The schema accepts a number, an expression, or an object with a `value` and state-specific overrides.

Simple number:

```json
180
```

Object form:

```json
{
  "value": 180,
  "pressed": 120,
  "disabled": 0
}
```

## **Colors, gradients, and brushes**

### `Color`

A `Color` describes a color value. It supports hex, RGB, HSL, and HSV color formats.

**Accepted forms:**

- A hex string
- An array containing one to four numbers or expressions
- An object using `value`, `rgb`, `hsl`, `hsv`, `type`, individual color channels, state overrides, and optional transition metadata

Hex string:

```json
"#3366CC"
```

Array form:

```json
[51, 102, 204]
```

Channel object:

```json
{
  "r": 51,
  "g": 102,
  "b": 204,
  "a": 1
}
```

HSL-style object:

```json
{
  "h": 220,
  "s": 60,
  "l": 50,
  "a": 1
}
```

Wrapped format:

```json
{
  "rgb": [51, 102, 204]
}
```

Explicit type:

```json
{
  "type": "HSV",
  "value": [51, 102, 204]
}
```

State-linked color:

```json
{
  "value": "#3366CC",
  "hovering": "#4779E8",
  "pressed": "#244B9E",
  "disabled": "#8793A8"
}
```

Animated color:

```json
{
  "value": "#3366CC",
  "hovering": "#4779E8",
  "transition": 160,
  "curve": "ease-out"
}
```

### `Gradient`

A `Gradient` blends two or more color stops. It is an object with:

| Property | Type                 | What it describes               |
| -------- | -------------------- | ------------------------------- |
| `start`  | `Point`              | Start point                     |
| `end`    | `Point`              | End point                       |
| `radial` | State-linked boolean | Radial setting                  |
| `global` | State-linked boolean | Global setting                  |
| `colors` | Array of color stops | The colors used in the gradient |

A gradient must contain at least two color stops. Each stop uses the Color structure and can include a `position` using `Value`. If no `position` is supplied, it will equally space the colors.

Example with two stops:

```json
{
  "start": [0, 0],
  "end": [1, 0],
  "colors": [
    {
      "value": "#23395B",
      "position": 0
    },
    {
      "value": "#4F7CAC",
      "position": 1
    }
  ]
}
```

Example with three stops:

```json
{
  "start": [0, 0],
  "end": [0, 1],
  "colors": [
    { "value": "#1B263B", "position": 0 },
    { "value": "#415A77", "position": 0.5 },
    { "value": "#778DA9", "position": 1 }
  ]
}
```

Example with a radial setting:

```json
{
  "start": [0.5, 0.5],
  "end": [1, 1],
  "radial": true,
  "colors": [
    { "value": "#F7B267", "position": 0 },
    { "value": "#F79D65", "position": 1 }
  ]
}
```

### `Brush`

A `Brush` is the paint used to fill or color something. It can be either:

- A single Color, or
- A Gradient

Solid brush:

```json
"#263449"
```

Gradient brush:

```json
{
  "start": [0, 0],
  "end": [1, 0],
  "colors": [
    { "value": "#263449", "position": 0 },
    { "value": "#456A91", "position": 1 }
  ]
}
```

A brush is used by properties such as rectangle `fill` and `stroke`, text `color`, and image tint `color`.

## **Fonts**

### `Font`

A `Font` describes a font file or font map. It can be a string or an object. In the case of a font file, it must explicitly set the `size` field. A font map gets its character size from the the font map image.

String form:

```json
"fonts/Inter-Regular.ttf"
```

Object form:

```json
{
  "font": "fonts/Inter-Regular.ttf",
  "size": 14
}
```

The object form supports:

| Property          | Type                   | Description                               |
| ----------------- | ---------------------- | ----------------------------------------- |
| `font`            | String                 | Font file                                 |
| `size`            | Number or string       | Font size                                 |
| `map`             | String                 | Font map image                            |
| `description`     | String or object       | Font map description                      |
| `extends`         | Inheritance field      | Theme extension                           |
| `$`-prefixed keys | Variable-style entries | Theme variables                           |

Example with a font-map:

```json
{
  "map": "ui-font.png",
  "description": "ui-font.json"
}
```

Where the png contains all the supported font characters, and the json file describes where each letter is located. For example:

```json
{
    "default-spacing": 1,
    "a": { "location": [0, 30, 6, 14] },
    "b": { "location": [7, 30, 6, 14] },
    "c": { "location": [14, 30, 6, 14] },
    "d": { "location": [21, 30, 6, 14] },
    "e": { "location": [28, 30, 6, 14] },
    ...
    "T": { 
      "pre-spacing": 0,
      "post-spacing": 1,
      "location": [42, 15, 8, 14], 
      "exceptions": [{ 
        "post-spacing": -2, 
        "before": ["a", "c", "d", "e", "f", "g", "m", "n", "o", "p", "q", "r", "s", "u", "v", "w", "x", "y", "z"] 
      }, { 
        "pre-spacing": -3, 
        "after": ["a", "b", "c", "e", "f", "g", "h", "k", "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z"]
      }] 
    },
    ...
}
```

Each letter in this definition has a `pre-spacing` of 0, and a `post-spacing` equal to the `default-spacing`, unless otherwise specified. And using `exceptions`, you can change the spacing for a letter depending on what letters it is `before` or `after`.

## **Drawable elements**

### `Drawable`

A `Drawable` is a compositional visual element in the theme system. It can describe more than a single color or font. For example, a button background with a border, a card with an image and title, or a layered decorative element.

A drawable is an object containing one or more drawable-layer properties

A drawable can also include:

| Property          | Type                   | Purpose                             |
| ----------------- | ---------------------- | ----------------------------------- |
| `value-position`  | `Point`                | Position for a value                |
| `value-align`     | State-linked alignment | Alignment for a value               |
| `extends`         | Inheritance field      | Extends another theme element       |
| `$`-prefixed keys | Variable-style entries | Variables, if supported by the host |

Simplest drawable:

```json
"#263449"
```

Drawable containing a rectangle:

```json
{
  "rect": {
    "fill": "#263449",
    "border-radius": 8,
    "width": 180,
    "height": 48
  }
}
```

Drawable with multiple named layers:

```json
{
  "layers": {
    "background": {
      "rect": {
        "fill": "#263449",
        "border-radius": 12,
        "width": 240,
        "height": 120
      }
    },
    "highlight": {
      "rect": {
        "fill": "#FFFFFF",
        "border-radius": 12,
        "width": 240,
        "height": 1
      }
    }
  }
}
```

Each entry inside `layers` is itself a drawable layer. See Drawable layers and composition.

### **Drawable layers and composition**

A drawable layer is one part of a drawable. It can be a Brush directly, or an object containing visual content and layer settings.

A layer can contain:

- A rectangle (`rect`) or a list of rectangles (`rects`)
- An image (`image`) or a list of images (`images`)
- Text (`text`) or a list of text items (`texts`)
- Nested named `layers`
- A background brush (`background-color`)
- Transforms such as `translate`, `rotate`, and `scale`
- Animation settings
- Conditional or linked behavior

Example: a background plus a nested foreground layer:

```json
{
  "layers": {
    "background": {
      "rect": {
        "fill": "#182433",
        "border-radius": 14,
        "width": 260,
        "height": 150
      }
    },
    "foreground": {
      "layers": {
        "accent-bar": {
          "rect": {
            "fill": "#70C1B3",
            "width": 5,
            "height": 150
          }
        },
        "content": {
          "text": {
            "content": "Now playing",
            "position": [20, 28],
            "color": "#FFFFFF",
            "font": {
              "font": "fonts/Inter-SemiBold.ttf",
              "size": 16
            }
          }
        }
      }
    }
  }
}
```

The schema permits arbitrary names for entries inside `layers`, so names such as `background`, `accent-bar`, and `content` are examples chosen for readability.

#### **Layer transforms**

An entire layer can be translated using the translate property. For example:

```json
{
  "translate": [4, 2],
  "rect": {
    "fill": "#315C9B",
    "width": 120,
    "height": 40
  }
}
```

#### **Layer background**

`background-color` accepts a Brush, so it can be a solid color or a gradient.

```json
{
  "background-color": {
    "start": [0, 0],
    "end": [1, 0],
    "colors": [
      { "value": "#172A3A", "position": 0 },
      { "value": "#315C75", "position": 1 }
    ]
  }
}
```

### **Conditional and linked layers**

A drawable layer supports:

- `if`: an expression
- `link`: a variable name

Example conditional layer:

```json
{
  "if": "$value > 0.5",
  "rect": {
    "fill": "#70C1B3",
    "width": 6,
    "height": 24
  }
}
```

A layer can be linked to a specific variable. This affects things like image frames. By default all layers are linked to the main value, for example: for a knob or button this will be its value. For example:

```json
{
  "link": "$value",
  "rect": {
    "image": "image.png",
    "frames": 100,
    "frames-per-row": 10
  }
}
```

### **Rectangle shapes**

A drawable rectangle is a visual shape that can be used for backgrounds, borders, dividers, pills, badges, and simple geometric decoration.

A rectangle can be written under `rect` using these properties:

| Property          | Type                   | What it controls            |
| ----------------- | ---------------------- | --------------------------- |
| `align`           | State-linked alignment | Alignment                   |
| `fill`            | Brush                  | Interior paint              |
| `stroke`          | Brush                  | Outline paint               |
| `stroke-weight`   | `Value`                | Outline thickness           |
| `border-radius`   | `Value`                | Corner radius               |
| `dimensions`      | `Rect`                 | Full rectangular dimensions |
| `position`        | `Point`                | Position                    |
| `size`            | `Size Point`           | Width and height            |
| `x`, `y`          | `Value`                | Position coordinates        |
| `width`, `height` | `Value`                | Dimensions                  |

Simple filled rectangle:

```json
{
  "rect": {
    "fill": "#263449",
    "width": 180,
    "height": 48
  }
}
```

Rounded rectangle:

```json
{
  "rect": {
    "fill": "#4263EB",
    "border-radius": 12,
    "width": 180,
    "height": 48
  }
}
```

Outlined rectangle:

```json
{
  "rect": {
    "fill": "#172033",
    "stroke": "#6C8CFF",
    "stroke-weight": 2,
    "border-radius": 8,
    "width": 220,
    "height": 100
  }
}
```

Position and size form:

```json
{
  "rect": {
    "fill": "#263449",
    "position": [16, 20],
    "size": [180, 48]
  }
}
```

State-linked fill and radius:

```json
{
  "rect": {
    "fill": {
      "value": "#4263EB",
      "hovering": "#5475FF",
      "pressed": "#304FC4"
    },
    "border-radius": {
      "value": 10,
      "hovering": 14
    },
    "width": 180,
    "height": 48
  }
}
```

#### **Rectangle shorthand fields**

The layer schema also exposes rectangle properties at the layer level using a `rect-` prefix:

- `rect-align`
- `rect-fill`
- `rect-stroke`
- `rect-stroke-weight`
- `rect-border-radius`
- `rect-dimensions`
- `rect-position`
- `rect-size`
- `rect-x`, `rect-y`
- `rect-width`, `rect-height`

Example:

```json
{
  "rect-fill": "#263449",
  "rect-border-radius": 10,
  "rect-width": 180,
  "rect-height": 48
}
```

A `rects` collection lets a layer contain multiple rectangles. Each item can be a four-item array or a rectangle object.

```json
{
  "rects": [
    [0, 0, 200, 80],
    {
      "fill": "#70C1B3",
      "position": [0, 0],
      "size": [5, 80]
    }
  ]
}
```

The array form describes the rectangle's four values. Use an object when the rectangle also needs styling such as fill, stroke, or radius.

### **Images**

Drawable images represent image assets used in a theme, such as icons, textures, artwork, or other visual resources.

An image can be supplied as a string or as an object. The object supports:

| Property                            | Type                   | What it controls                |
| ----------------------------------- | ---------------------- | ------------------------------- |
| `source`                            | String                 | Image path                      |
| `color`                             | Brush                  | Image color/tint                |
| `clip`                              | `Rect`                 | Clipping rectangle              |
| `offset`                            | `Point`                | Offset                          |
| `offset-x`, `offset-y`              | `Value`                | Individual offsets              |
| `size`                              | `Size Point`           | Image size                      |
| `width`, `height`                   | `Value`                | Image dimensions                |
| `position`                          | `Rect`                 | Image position and dimensions   |
| `position-x`, `position-y`          | `Value`                | Position coordinates            |
| `position-width`, `position-height` | `Value`                | Position dimensions             |
| `edges`                             | Array                  | Edge settings                   |
| `align`                             | State-linked alignment | Alignment                       |
| `frames-per-row`                    | Number or string       | Sprite-sheet layout setting     |
| `frames`                            | Number or string       | Frame count setting             |
| `frames-repeat`                     | Number or string       | Frame repetition setting        |

Simple image string:

```json
"images/icons/play.png"
```

Image object:

```json
{
  "source": "images/icons/play.png",
  "size": [24, 24],
  "align": "center"
}
```

Image with position and clipping:

```json
{
  "source": "images/cover-art.png",
  "position": [0, 0, 160, 160],
  "clip": [0, 0, 160, 160]
}
```

Using an image as a mask:

```json
{
  "source": "images/icons/star.png",
  "color": "#F7B267",
  "size": [20, 20]
}
```

Sprite-sheet-style image settings:

```json
{
  "source": "images/animation/spritesheet.png",
  "frames-per-row": 4,
  "frames": 12,
  "frames-repeat": 1
}
```

#### **Image shorthand fields**

At the layer level, image settings are also available with an `image-` prefix:

- `image`, `image-color`, `image-clip`
- `image-offset`, `image-offset-x`, `image-offset-y`
- `image-size`, `image-width`, `image-height`
- `image-position`, `image-position-x`, `image-position-y`
- `image-position-width`, `image-position-height`
- `image-edges`, `image-align`, `image-source`
- `frames-per-row`, `frames`, `frames-repeat`

Example:

```json
{
  "image": "images/icons/play.png",
  "image-size": [24, 24],
  "image-align": "center"
}
```

An `images` collection holds multiple image entries:

```json
{
  "images": [
    {
      "source": "images/icons/previous.png",
      "size": [20, 20]
    },
    {
      "source": "images/icons/play.png",
      "size": [28, 28]
    },
    {
      "source": "images/icons/next.png",
      "size": [20, 20]
    }
  ]
}
```

### **Text**

Drawable text represents text rendered inside a theme element.

Text content can be:

- A single string
- An array of strings
- An object with content and styling/position properties

The text object supports:

| Property                   | Type                                         | What it controls       |
| -------------------------- | -------------------------------------------- | ---------------------- |
| `content`                  | String or array of strings                   | Text to display        |
| `overflow`                 | `visible` or `dots`                          | Overflow handling      |
| `round-position`           | `floor`, `ceil`, `round`, `trunc`, or `none` | Position rounding      |
| `position`                 | `Point`                                      | Text position          |
| `position-x`, `position-y` | `Value`                                      | Individual coordinates |
| `align`                    | State-linked alignment                       | Text alignment         |
| `frames`                   | Number or string                             | Text frame setting     |
| `color`                    | Brush                                        | Text color             |
| `font`                     | `Font`                                       | Text font              |

Simple text:

```json
"Text"
```

Text object:

```json
{
  "content": "Text",
  "position": [16, 28],
  "color": "#FFFFFF",
  "font": {
    "font": "fonts/Inter-SemiBold.ttf",
    "size": 14
  }
}
```

Centered text:

```json
{
  "content": "Centered Text",
  "position": [90, 24],
  "align": "center",
  "color": "#FFFFFF",
  "font": {
    "font": "fonts/Inter-Medium.ttf",
    "size": 15
  }
}
```

Text with overflow dots:

```json
{
  "content": "A very long text with many letters that might overflow",
  "position": [12, 24],
  "overflow": "dots",
  "color": "#FFFFFF",
  "font": {
    "font": "fonts/Inter-Regular.ttf",
    "size": 13
  }
}
```


#### **Text shorthand fields**

Layer-level text settings are also available with these names:

- `text-overflow`
- `text-round-position`
- `text-position`, `text-position-x`, `text-position-y`
- `text-align`
- `text-frames`
- `text-color`
- `font`

Example:

```json
{
  "text": "Hello",
  "text-position": [12, 24],
  "text-align": "left",
  "text-color": "#FFFFFF",
  "font": {
    "font": "fonts/Inter-Regular.ttf",
    "size": 14
  }
}
```

A `texts` collection can contain several strings or text objects:

```json
{
  "texts": [
    {
      "content": "Text",
      "position": [16, 20],
      "color": "#AAB7C4",
      "font": {
        "font": "fonts/Inter-Medium.ttf",
        "size": 10
      }
    },
    {
      "content": "More Text",
      "position": [16, 48],
      "color": "#FFFFFF",
      "font": {
        "font": "fonts/Inter-SemiBold.ttf",
        "size": 18
      }
    }
  ]
}
```

### **Animations**

The schema supports named animation definitions and animation settings on drawable layers.

An animation requires a `name` string, which is used to reference the animation value in expressions. It can also include:

| Property        | Type                 | Description           |
| --------------- | -------------------- | --------------------- |
| `name`          | String (required)    | Animation name        |
| `duration`      | State-linked number  | Duration setting      |
| `bidirectional` | State-linked boolean | Bidirectional setting |
| `active`        | State-linked boolean | Active setting        |
| `retrigger`     | State-linked boolean | Retrigger setting     |
| `loop`          | State-linked number  | Loop setting          |
| `idle`          | State-linked number  | Idle setting          |

Example:

```json
"animation": {
  "name": "$animation",
  "duration": 300,
  "bidirectional": true,
  "active": true,
  "retrigger": false,
  "loop": 2,
  "idle": 0
}
```

Multiple animations:

```json
"animation": [
  {
    "name": "$animation0",
    "duration": 200,
    "active": true
  },
  {
    "name": "$animation1",
    "duration": 300,
    "active": false
  }
]
```

Usage of an animation:

```json
{
  "animation": {
    "name": "$animation",
    "duration": 200,
    "active": true
  },
  "rect": {
    "fill": ["$animation * 255", 0, 0]
  }
}
```

#### **Layer-level animation settings**

Instead of placing all settings inside the animation object, a layer also exposes:

- `animation-duration`
- `animation-bidirectional`
- `animation-active`
- `animation-retrigger`
- `animation-loop`
- `animation-idle`

Example:

```json
{
  "animation": {
    "name": "$animation"
  },
  "animation-duration": 220,
  "animation-active": true,
  "animation-loop": 1
}
```

## **Text areas**

A `Text Area` describes the appearance of a text area. It is an object with these properties:

| Property            | Type       | What it styles                     |
| ------------------- | ---------- | ---------------------------------- |
| `font`              | `Font`     | Text font                          |
| `placeholder-color` | `Color`    | Placeholder text                   |
| `text-color`        | `Color`    | Entered text                       |
| `caret-color`       | `Color`    | Text insertion caret               |
| `selection-color`   | `Color`    | Selected text/background treatment |
| `background`        | `Drawable` | Text-area background               |

Example:

```json
{
  "font": {
    "font": "fonts/Inter-Regular.ttf",
    "size": 14
  },
  "placeholder-color": "#7F8A99",
  "text-color": "#F4F7FA",
  "caret-color": "#70C1B3",
  "selection-color": "#345B78",
  "background": {
    "rect": {
      "fill": "#182433",
      "stroke": "#34465A",
      "stroke-weight": 1,
      "border-radius": 8,
      "width": 280,
      "height": 44
    }
  }
}
```

## Spektral theme structure

This defines all the components in Spektral's UI, and their theme element types. 

Many components additionally contain a `position` rectangle, this can change the position of the UI component.

- `theme-name`
- `modulation-dragable`, `vumeter` → [Drawable](#drawable)
- `parameter-value-tooltip` → [Text Area](#text-area)
- **`body/`**
  - `background`, `decoration`, `new-version`, `title-bar` → [Drawable](#drawable)
  - `description` → [Text Area](#text-area)
  - **`animations/`**
    - `flask1`, `flask2`, `flask3`, `link1`, `link2`, `link3`, `link4`, `link5` → [Drawable](#drawable)
  - **`effect-section/`**
    - `background`, `foreground`, `tab-button` → [Drawable](#drawable)
    - **`chorus/`**
      - `background`, `foreground` → [Drawable](#drawable)
      - **`display/`**
        - `display-color` → [Brush](#brush)
      - **`parameters/`**
        - `depth`, `feedback`, `mix`, `rate`, `voices` → [Drawable](#drawable)
    - **`compressor/`**
      - `background`, `foreground` → [Drawable](#drawable)
      - **`display/`**
        - `display-color` → [Brush](#brush)
      - **`parameters/`**
        - `attack`, `mix`, `ratio`, `release`, `threshold` → [Drawable](#drawable)
    - **`delay/`**
      - `background`, `display`, `foreground` → [Drawable](#drawable)
      - **`parameters/`**
        - `color`, `feedback`, `mix`, `ping-pong`, `time` → [Drawable](#drawable)
    - **`distortion/`**
      - `background`, `foreground` → [Drawable](#drawable)
      - **`display/`**
        - **`graph/`**
          - `fill`, `grid`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
      - **`parameters/`**
        - `bias`, `color`, `drive`, `mix`, `type` → [Drawable](#drawable)
    - **`filter/`**
      - `background`, `foreground` → [Drawable](#drawable)
      - **`display/`**
        - **`graph/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
      - **`parameters/`**
        - `frequency`, `gain`, `mix`, `resonance`, `type` → [Drawable](#drawable)
      - **`spectrum/`**
        - `fill`, `stroke` → [Brush](#brush)
        - `stroke-weight` → [Value](#value)
    - **`flanger/`**
      - `background`, `foreground` → [Drawable](#drawable)
      - **`display/`**
        - `display-color` → [Brush](#brush)
        - `stroke-weight` → [Value](#value)
      - **`parameters/`**
        - `depth`, `feedback`, `invert-phase`, `mix`, `rate` → [Drawable](#drawable)
    - **`parameters/`**
      - `effect`, `enable` → [Drawable](#drawable)
    - **`reverb/`**
      - `background`, `foreground` → [Drawable](#drawable)
      - **`display/`**
        - `display-color` → [Color](#color)
      - **`parameters/`**
        - `color`, `freeze`, `mix`, `size`, `time` → [Drawable](#drawable)
  - **`filter-section/`**
    - `background`, `foreground`, `tab-button` → [Drawable](#drawable)
    - **`graph/`**
      - `background`, `curve-point`, `foreground`, `main-point` → [Drawable](#drawable)
      - `edit-value`, `edit-value-popup` → [Text Area](#text-area)
      - `show-value-tooltip` → [Value](#value)
      - **`context-menu/`**
        - `add-point`, `copy-graph`, `copy-points`, `curve-type`, `delete-point`, `delete-points`, `divider`, `duplicate-points`, `enter-value`, `enter-x`, `enter-y`, `export-graph`, `flip-horizontal`, `flip-vertical`, `import-graph`, `paste-graph`, `paste-points`, `redo`, `reset-graph`, `undo`, `vertical-divider` → [Drawable](#drawable)
      - **`grid/`**
        - `color` → [Brush](#brush)
        - `stroke-weight` → [Value](#value)
      - **`line/`**
        - `fill`, `stroke` → [Brush](#brush)
        - `stroke-weight` → [Value](#value)
      - **`phase/`**
        - `color` → [Brush](#brush)
        - `stroke-weight` → [Value](#value)
      - **`select/`**
        - `fill`, `stroke` → [Brush](#brush)
        - `stroke-weight` → [Value](#value)
      - **`stretch/`**
        - `bottom`, `bottom-left`, `bottom-right`, `left`, `right`, `top`, `top-left`, `top-right` → [Drawable](#drawable)
        - `fill`, `remap-fill`, `remap-stroke`, `stroke` → [Brush](#brush)
        - `remap-stroke-weight`, `stroke-weight` → [Value](#value)
      - **`tooltip/`**
        - `background` → [Drawable](#drawable)
        - `text-color` → [Brush](#brush)
    - **`parameters/`**
      - `drive`, `enable`, `frequency`, `morph`, `resonance`, `steep`, `type` → [Drawable](#drawable)
    - **`spectrum/`**
      - `fill`, `stroke` → [Brush](#brush)
      - `stroke-weight` → [Value](#value)
  - **`macro-section/`**
    - `background`, `foreground`, `modulation-handle` → [Drawable](#drawable)
    - `edit-name` → [Text Area](#text-area)
    - **`parameters/`**
      - `macro1`, `macro2`, `macro3`, `macro4` → [Drawable](#drawable)
  - **`main-section/`**
    - `background`, `foreground`, `spectral-position`, `tab-button` → [Drawable](#drawable)
    - **`alterant-tab/`**
      - `add-button`, `background`, `chain-tabs`, `chain-type-tabs`, `delete-button`, `foreground`, `param-chain-tabs`, `param-output`, `parameter`, `tab-button`, `table-chain-tabs`, `table-input` → [Drawable](#drawable)
      - **`graph/`**
        - `cepstral-window-tab`, `data-type`, `deterministic`, `graph-morph`, `grid-x`, `grid-y`, `logarithmic`, `stereo`, `sync`, `type`, `wrap` → [Drawable](#drawable)
        - `graph-browser-location`, `position` → [Rect](#rect)
        - **`bar-graph/`**
          - `edit-value` → [Text Area](#text-area)
          - `fill`, `stroke` → [Brush](#brush)
          - `graph-browser-location`, `position` → [Rect](#rect)
          - `stroke-weight` → [Value](#value)
          - **`grid/`**
            - `color` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
        - **`cepstrum-window/`**
          - `background`, `curve-point`, `foreground`, `main-point` → [Drawable](#drawable)
          - `edit-value` → [Text Area](#text-area)
          - **`context-menu/`**
            - `add-point`, `copy-graph`, `copy-points`, `curve-type`, `delete-point`, `delete-points`, `divider`, `duplicate-points`, `enter-value`, `enter-x`, `enter-y`, `export-graph`, `flip-horizontal`, `flip-vertical`, `import-graph`, `paste-graph`, `paste-points`, `redo`, `reset-graph`, `undo`, `vertical-divider` → [Drawable](#drawable)
          - **`grid/`**
            - `color` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`line/`**
            - `fill`, `stroke` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`phase/`**
            - `color` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`select/`**
            - `fill`, `stroke` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`stretch/`**
            - `bottom`, `bottom-left`, `bottom-right`, `left`, `right`, `top`, `top-left`, `top-right` → [Drawable](#drawable)
            - `fill`, `remap-fill`, `remap-stroke`, `stroke` → [Brush](#brush)
            - `remap-stroke-weight`, `stroke-weight` → [Value](#value)
        - **`channel-select/`**
          - `left`, `left-right`, `mid`, `mid-side`, `right`, `side` → [Drawable](#drawable)
        - **`eq-graph/`**
          - `background`, `curve-point`, `foreground`, `main-point` → [Drawable](#drawable)
          - `edit-value` → [Text Area](#text-area)
          - **`context-menu/`**
            - `add-point`, `copy-graph`, `copy-points`, `curve-type`, `delete-point`, `delete-points`, `divider`, `duplicate-points`, `enter-value`, `enter-x`, `enter-y`, `export-graph`, `flip-horizontal`, `flip-vertical`, `import-graph`, `paste-graph`, `paste-points`, `redo`, `reset-graph`, `undo`, `vertical-divider` → [Drawable](#drawable)
          - **`grid/`**
            - `color` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`line/`**
            - `fill`, `stroke` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`phase/`**
            - `color` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`select/`**
            - `fill`, `stroke` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`stretch/`**
            - `bottom`, `bottom-left`, `bottom-right`, `left`, `right`, `top`, `top-left`, `top-right` → [Drawable](#drawable)
            - `fill`, `remap-fill`, `remap-stroke`, `stroke` → [Brush](#brush)
            - `remap-stroke-weight`, `stroke-weight` → [Value](#value)
        - **`graph-curve-left/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`graph-curve-right/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`graph-frames/`**
          - `add-frame`, `background`, `frame`, `scrollbar` → [Drawable](#drawable)
          - `add-frames` → [Text Area](#text-area)
        - **`line-graph/`**
          - `background`, `curve-point`, `foreground`, `main-point` → [Drawable](#drawable)
          - `edit-value` → [Text Area](#text-area)
          - **`context-menu/`**
            - `add-point`, `copy-graph`, `copy-points`, `curve-type`, `delete-point`, `delete-points`, `divider`, `duplicate-points`, `enter-value`, `enter-x`, `enter-y`, `export-graph`, `flip-horizontal`, `flip-vertical`, `import-graph`, `paste-graph`, `paste-points`, `redo`, `reset-graph`, `undo`, `vertical-divider` → [Drawable](#drawable)
          - **`grid/`**
            - `color` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`line/`**
            - `fill`, `stroke` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`phase/`**
            - `color` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`select/`**
            - `fill`, `stroke` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`stretch/`**
            - `bottom`, `bottom-left`, `bottom-right`, `left`, `right`, `top`, `top-left`, `top-right` → [Drawable](#drawable)
            - `fill`, `remap-fill`, `remap-stroke`, `stroke` → [Brush](#brush)
            - `remap-stroke-weight`, `stroke-weight` → [Value](#value)
        - **`scrollbar/`**
          - `background`, `handle` → [Drawable](#drawable)
        - **`spectral-display/`**
          - `left-color`, `left-stroke`, `overlap-color`, `overlap-stroke`, `right-color`, `right-stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
      - **`input-toggles/`**
        - `background`, `button`, `combiner`, `layered-toggle`, `toggle` → [Drawable](#drawable)
      - **`ordering-view/`**
        - `background` → [Drawable](#drawable)
      - **`output-toggles/`**
        - `background`, `button`, `combiner`, `layered-toggle`, `toggle` → [Drawable](#drawable)
      - **`param-input-toggles/`**
        - `background`, `button`, `combiner`, `layered-toggle`, `toggle` → [Drawable](#drawable)
      - **`table-output-toggles/`**
        - `background`, `button`, `combiner`, `layered-toggle`, `toggle` → [Drawable](#drawable)
    - **`alterant-tab-button/`**
    - **`edit-table-tab/`**
      - `add-frame`, `background`, `frame`, `scrollbar` → [Drawable](#drawable)
      - `add-frames` → [Text Area](#text-area)
      - **`frame-display/`**
        - `background`, `layer-edit-button`, `stereo-edit-button` → [Drawable](#drawable)
        - `edit-value`, `frame-name` → [Text Area](#text-area)
        - `left-color`, `left-stroke`, `overlap-color`, `overlap-stroke`, `right-color`, `right-stroke` → [Brush](#brush)
        - `stroke-weight` → [Value](#value)
        - **`scrollbar/`**
          - `background`, `handle` → [Drawable](#drawable)
    - **`matrix-tab/`**
      - `background`, `foreground`, `modulation`, `parameter`, `scrollbar`, `tab-button` → [Drawable](#drawable)
      - **`meta-data/`**
        - `background`, `bipolar`, `foreground`, `grid-x`, `grid-y`, `multiply` → [Drawable](#drawable)
        - `graph-browser-location`, `position` → [Rect](#rect)
        - `name` → [Text Area](#text-area)
        - **`graph/`**
          - `background`, `curve-point`, `foreground`, `main-point` → [Drawable](#drawable)
          - `edit-value` → [Text Area](#text-area)
          - **`context-menu/`**
            - `add-point`, `copy-graph`, `copy-points`, `curve-type`, `delete-point`, `delete-points`, `divider`, `duplicate-points`, `enter-value`, `enter-x`, `enter-y`, `export-graph`, `flip-horizontal`, `flip-vertical`, `import-graph`, `paste-graph`, `paste-points`, `redo`, `reset-graph`, `undo`, `vertical-divider` → [Drawable](#drawable)
          - **`grid/`**
            - `color` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`line/`**
            - `fill`, `stroke` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`phase/`**
            - `color` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`select/`**
            - `fill`, `stroke` → [Brush](#brush)
            - `stroke-weight` → [Value](#value)
          - **`stretch/`**
            - `bottom`, `bottom-left`, `bottom-right`, `left`, `right`, `top`, `top-left`, `top-right` → [Drawable](#drawable)
            - `fill`, `remap-fill`, `remap-stroke`, `stroke` → [Brush](#brush)
            - `remap-stroke-weight`, `stroke-weight` → [Value](#value)
      - **`mod-routing/`**
        - `background`, `foreground` → [Drawable](#drawable)
        - `name` → [Text Area](#text-area)
        - **`sources/`**
          - `background`, `scrollbar`, `source` → [Drawable](#drawable)
      - **`sources/`**
        - `aftertouch`, `envelope1`, `envelope2`, `envelope3`, `envelope4`, `envelope5`, `lfo1`, `lfo2`, `lfo3`, `lfo4`, `lfo5`, `macro1`, `macro2`, `macro3`, `macro4`, `mod-wheel`, `mpe-pitch`, `mpe-pressure`, `mpe-timbre`, `note`, `pitch-bend`, `random`, `random-discrete`, `spectral1`, `spectral2`, `spectral3`, `spectral4`, `spectral5`, `velocity` → [Drawable](#drawable)
    - **`matrix-tab-button/`**
    - **`presets-tab/`**
      - `background`, `foreground` → [Drawable](#drawable)
      - **`preset-bank/`**
        - `add-folder`, `all`, `background`, `factory`, `favorite`, `folder`, `refresh`, `scrollbar`, `user` → [Drawable](#drawable)
      - **`preset-table/`**
        - `background`, `scrollbar` → [Drawable](#drawable)
        - `search-bar` → [Text Area](#text-area)
        - **`column/`**
          - `author`, `favorite`, `name`, `type` → [Drawable](#drawable)
        - **`message-popup/`**
          - `background`, `cancel`, `foreground`, `okay` → [Drawable](#drawable)
          - `line-1`, `line-2` → [Text Area](#text-area)
        - **`row/`**
          - `author`, `background`, `favorite`, `name`, `type` → [Drawable](#drawable)
        - **`rows/`**
          - `background` → [Drawable](#drawable)
      - **`save-preset/`**
        - `author`, `description`, `name`, `type` → [Text Area](#text-area)
        - `background`, `folder`, `foreground`, `save-button` → [Drawable](#drawable)
        - **`popup/`**
          - `background`, `foreground` → [Drawable](#drawable)
          - **`message/`**
            - `line1`, `line2` → [Text Area](#text-area)
    - **`presets-tab-button/`**
    - **`routing-tab/`**
      - `background` → [Drawable](#drawable)
      - **`combiner/`**
        - `combiner`, `level`, `toggle` → [Drawable](#drawable)
        - **`filter/`**
          - `toggle` → [Drawable](#drawable)
      - **`effect/`**
        - `post-level`, `pre-level`, `toggle`, `topology` → [Drawable](#drawable)
      - **`feedback/`**
        - `delay`, `toggle` → [Drawable](#drawable)
      - **`filter/`**
        - `post-level`, `pre-level`, `topology` → [Drawable](#drawable)
        - **`effect/`**
          - `toggle` → [Drawable](#drawable)
      - **`oscillator/`**
        - `toggle` → [Drawable](#drawable)
        - **`spectral-chain/`**
          - `button`, `combiner`, `layered-toggle`, `toggle` → [Drawable](#drawable)
        - **`spectral-param/`**
          - `button`, `combiner`, `layered-toggle`, `toggle` → [Drawable](#drawable)
      - **`table/`**
        - `button` → [Drawable](#drawable)
    - **`routing-tab-button/`**
    - **`settings-tab/`**
      - `active-voices`, `auto-bipolar`, `background`, `classic-theme`, `clean-theme`, `cpu-usage`, `custom-theme`, `export-quality`, `foreground`, `graph-folder`, `gui-usage`, `live-quality`, `open-default-theme`, `preset-folder`, `reload-theme`, `sample-rate`, `show-piano`, `spekpal`, `synth-version`, `table-folder`, `theme`, `threading`, `touch-mode`, `ui-animations`, `ui-decorations`, `ui-displays`, `zoom` → [Drawable](#drawable)
    - **`settings-tab-button/`**
    - **`spectral-display/`**
      - `fill` → [Color](#color)
      - `position`, `table-browser-location` → [Rect](#rect)
      - `tab-button` → [Drawable](#drawable)
      - **`scrollbar/`**
        - `background`, `handle` → [Drawable](#drawable)
    - **`spectral-indicator/`**
      - `background`, `fill` → [Color](#color)
    - **`spectral-table/`**
      - `tab-button` → [Drawable](#drawable)
      - `table-browser-location` → [Rect](#rect)
      - **`parameters/`**
        - `position`, `record`, `record-overlap`, `record-stereo`, `record-type` → [Drawable](#drawable)
  - **`midi-section/`**
    - `background`, `foreground` → [Drawable](#drawable)
    - **`parameters/`**
      - `glide`, `glide-mode`, `legato`, `mod-wheel`, `pitch-bend`, `transpose`, `voices`, `volume` → [Drawable](#drawable)
    - **`sources/`**
      - `aftertouch`, `mod-wheel`, `note`, `pitch-bend`, `random`, `velocity` → [Drawable](#drawable)
  - **`modulation-section/`**
    - `background`, `foreground` → [Drawable](#drawable)
    - **`envelope/`**
      - `background`, `foreground`, `tab-button`, `tabs` → [Drawable](#drawable)
      - **`graph/`**
        - `background`, `curve-point`, `foreground`, `main-point` → [Drawable](#drawable)
        - `edit-value` → [Text Area](#text-area)
        - **`context-menu/`**
          - `add-point`, `copy-graph`, `copy-points`, `curve-type`, `delete-point`, `delete-points`, `divider`, `duplicate-points`, `enter-value`, `enter-x`, `enter-y`, `export-graph`, `flip-horizontal`, `flip-vertical`, `import-graph`, `paste-graph`, `paste-points`, `redo`, `reset-graph`, `undo`, `vertical-divider` → [Drawable](#drawable)
        - **`grid/`**
          - `color` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`line/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`phase/`**
          - `color` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`select/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`stretch/`**
          - `bottom`, `bottom-left`, `bottom-right`, `left`, `right`, `top`, `top-left`, `top-right` → [Drawable](#drawable)
          - `fill`, `remap-fill`, `remap-stroke`, `stroke` → [Brush](#brush)
          - `remap-stroke-weight`, `stroke-weight` → [Value](#value)
      - **`modulation-handle/`**
      - **`parameters/`**
        - `attack`, `attack-curve`, `attack-level`, `decay`, `decay-curve`, `decay-level`, `delay`, `release`, `release-curve`, `sustain` → [Drawable](#drawable)
    - **`lfo/`**
      - `background`, `foreground`, `tab-button` → [Drawable](#drawable)
      - `graph-browser-location`, `position` → [Rect](#rect)
      - **`graph/`**
        - `background`, `curve-point`, `foreground`, `main-point` → [Drawable](#drawable)
        - `edit-value` → [Text Area](#text-area)
        - **`context-menu/`**
          - `add-point`, `copy-graph`, `copy-points`, `curve-type`, `delete-point`, `delete-points`, `divider`, `duplicate-points`, `enter-value`, `enter-x`, `enter-y`, `export-graph`, `flip-horizontal`, `flip-vertical`, `import-graph`, `paste-graph`, `paste-points`, `redo`, `reset-graph`, `undo`, `vertical-divider` → [Drawable](#drawable)
        - **`grid/`**
          - `color` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`line/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`phase/`**
          - `color` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`select/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`stretch/`**
          - `bottom`, `bottom-left`, `bottom-right`, `left`, `right`, `top`, `top-left`, `top-right` → [Drawable](#drawable)
          - `fill`, `remap-fill`, `remap-stroke`, `stroke` → [Brush](#brush)
          - `remap-stroke-weight`, `stroke-weight` → [Value](#value)
      - **`modulation-handle/`**
      - **`parameters/`**
        - `grid-x`, `grid-y`, `mix`, `mode`, `phase`, `smooth`, `sync`, `tempo`, `time`, `transpose` → [Drawable](#drawable)
  - **`oscillator-section/`**
    - `background`, `foreground`, `tab-button` → [Drawable](#drawable)
    - **`additive/`**
      - `background`, `foreground` → [Drawable](#drawable)
      - **`parameters/`**
        - `freeze`, `frequency-link`, `frequency-link-on-trigger`, `frequency-skew`, `frequency-stretch`, `phase-dispersion`, `phase-mode`, `unison-amount`, `unison-mode`, `unison-voices`, `width` → [Drawable](#drawable)
      - **`partial-display/`**
        - `color`, `grid-color` → [Color](#color)
    - **`granular/`**
      - `background`, `foreground` → [Drawable](#drawable)
      - **`parameters/`**
        - `distortion-amount`, `freeze`, `phase-distortion`, `phase-offset`, `unison-amount`, `unison-mode`, `unison-voices`, `width` → [Drawable](#drawable)
      - **`waveform-display/`**
        - `color`, `history-color` → [Brush](#brush)
        - `stroke-weight` → [Value](#value)
    - **`parameters/`**
      - `algorithm`, `attack`, `enable`, `level`, `normalize`, `offset`, `pan`, `release`, `shift`, `transpose` → [Drawable](#drawable)
    - **`resonator/`**
      - `background`, `foreground` → [Drawable](#drawable)
      - **`exciter-display/`**
        - `fill`, `stroke` → [Brush](#brush)
        - `stroke-weight` → [Value](#value)
      - **`parameters/`**
        - `brightness`, `decay`, `decay-link`, `decay-link-on-trigger`, `exciter`, `exciter-type`, `freeze`, `frequency-link`, `frequency-link-on-trigger`, `frequency-stretch`, `input-link`, `output-link` → [Drawable](#drawable)
    - **`vocoder/`**
      - `background`, `foreground`, `tabs` → [Drawable](#drawable)
      - **`noise-eq/`**
        - `background`, `curve-point`, `foreground`, `main-point` → [Drawable](#drawable)
        - `edit-value` → [Text Area](#text-area)
        - **`context-menu/`**
          - `add-point`, `copy-graph`, `copy-points`, `curve-type`, `delete-point`, `delete-points`, `divider`, `duplicate-points`, `enter-value`, `enter-x`, `enter-y`, `export-graph`, `flip-horizontal`, `flip-vertical`, `import-graph`, `paste-graph`, `paste-points`, `redo`, `reset-graph`, `undo`, `vertical-divider` → [Drawable](#drawable)
        - **`grid/`**
          - `color` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`line/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`phase/`**
          - `color` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`select/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`stretch/`**
          - `bottom`, `bottom-left`, `bottom-right`, `left`, `right`, `top`, `top-left`, `top-right` → [Drawable](#drawable)
          - `fill`, `remap-fill`, `remap-stroke`, `stroke` → [Brush](#brush)
          - `remap-stroke-weight`, `stroke-weight` → [Value](#value)
      - **`noise-tab/`**
        - `background`, `foreground` → [Drawable](#drawable)
      - **`parameters/`**
        - `feedback`, `freeze`, `frequency-link`, `frequency-link-on-trigger`, `keytrack`, `noise-filter`, `noise-highpass`, `noise-level`, `noise-lowpass`, `noise-shaping`, `noise-width`, `resonance`, `resonance-link`, `shift`, `unison-amount`, `unison-mode`, `unison-voices`, `waveform`, `waveform-filter`, `waveform-level`, `waveform-lowpass`, `width` → [Drawable](#drawable)
      - **`vocoder-display/`**
        - `fill`, `stroke` → [Brush](#brush)
        - `stroke-weight` → [Value](#value)
      - **`vocoder-tab/`**
        - `background`, `foreground` → [Drawable](#drawable)
      - **`waveform-eq/`**
        - `background`, `curve-point`, `foreground`, `main-point` → [Drawable](#drawable)
        - `edit-value` → [Text Area](#text-area)
        - **`context-menu/`**
          - `add-point`, `copy-graph`, `copy-points`, `curve-type`, `delete-point`, `delete-points`, `divider`, `duplicate-points`, `enter-value`, `enter-x`, `enter-y`, `export-graph`, `flip-horizontal`, `flip-vertical`, `import-graph`, `paste-graph`, `paste-points`, `redo`, `reset-graph`, `undo`, `vertical-divider` → [Drawable](#drawable)
        - **`grid/`**
          - `color` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`line/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`phase/`**
          - `color` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`select/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`stretch/`**
          - `bottom`, `bottom-left`, `bottom-right`, `left`, `right`, `top`, `top-left`, `top-right` → [Drawable](#drawable)
          - `fill`, `remap-fill`, `remap-stroke`, `stroke` → [Brush](#brush)
          - `remap-stroke-weight`, `stroke-weight` → [Value](#value)
      - **`waveform-tab/`**
        - `background`, `foreground` → [Drawable](#drawable)
    - **`wavetable/`**
      - `background`, `foreground`, `tabs` → [Drawable](#drawable)
      - **`noise-eq/`**
        - `background`, `curve-point`, `foreground`, `main-point` → [Drawable](#drawable)
        - `edit-value` → [Text Area](#text-area)
        - **`context-menu/`**
          - `add-point`, `copy-graph`, `copy-points`, `curve-type`, `delete-point`, `delete-points`, `divider`, `duplicate-points`, `enter-value`, `enter-x`, `enter-y`, `export-graph`, `flip-horizontal`, `flip-vertical`, `import-graph`, `paste-graph`, `paste-points`, `redo`, `reset-graph`, `undo`, `vertical-divider` → [Drawable](#drawable)
        - **`grid/`**
          - `color` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`line/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`phase/`**
          - `color` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`select/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`stretch/`**
          - `bottom`, `bottom-left`, `bottom-right`, `left`, `right`, `top`, `top-left`, `top-right` → [Drawable](#drawable)
          - `fill`, `remap-fill`, `remap-stroke`, `stroke` → [Brush](#brush)
          - `remap-stroke-weight`, `stroke-weight` → [Value](#value)
      - **`noise-tab/`**
        - `background`, `foreground` → [Drawable](#drawable)
      - **`parameters/`**
        - `feedback`, `freeze`, `noise-filter`, `noise-highpass`, `noise-level`, `noise-lowpass`, `noise-shaping`, `noise-width`, `unison-amount`, `unison-mode`, `unison-voices`, `waveform`, `waveform-filter`, `waveform-level`, `waveform-lowpass`, `width` → [Drawable](#drawable)
      - **`waveform-eq/`**
        - `background`, `curve-point`, `foreground`, `main-point` → [Drawable](#drawable)
        - `edit-value` → [Text Area](#text-area)
        - **`context-menu/`**
          - `add-point`, `copy-graph`, `copy-points`, `curve-type`, `delete-point`, `delete-points`, `divider`, `duplicate-points`, `enter-value`, `enter-x`, `enter-y`, `export-graph`, `flip-horizontal`, `flip-vertical`, `import-graph`, `paste-graph`, `paste-points`, `redo`, `reset-graph`, `undo`, `vertical-divider` → [Drawable](#drawable)
        - **`grid/`**
          - `color` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`line/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`phase/`**
          - `color` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`select/`**
          - `fill`, `stroke` → [Brush](#brush)
          - `stroke-weight` → [Value](#value)
        - **`stretch/`**
          - `bottom`, `bottom-left`, `bottom-right`, `left`, `right`, `top`, `top-left`, `top-right` → [Drawable](#drawable)
          - `fill`, `remap-fill`, `remap-stroke`, `stroke` → [Brush](#brush)
          - `remap-stroke-weight`, `stroke-weight` → [Value](#value)
      - **`waveform-tab/`**
        - `background`, `foreground` → [Drawable](#drawable)
- **`browser-view/`**
  - `background`, `foreground` → [Drawable](#drawable)
  - **`alterants/`**
    - **`column/`**
      - `author`, `favorite`, `name` → [Drawable](#drawable)
    - **`row/`**
      - `author`, `background`, `favorite`, `name` → [Drawable](#drawable)
  - **`entries/`**
    - `background`, `scrollbar` → [Drawable](#drawable)
    - `search-bar` → [Text Area](#text-area)
    - **`rows/`**
      - `background` → [Drawable](#drawable)
  - **`filters/`**
    - `add-folder`, `all`, `background`, `factory`, `favorite`, `folder`, `scrollbar`, `user` → [Drawable](#drawable)
  - **`graphs/`**
    - **`column/`**
      - `author`, `favorite`, `name` → [Drawable](#drawable)
    - **`row/`**
      - `author`, `background`, `favorite`, `name` → [Drawable](#drawable)
  - **`tables/`**
    - **`column/`**
      - `author`, `favorite`, `name` → [Drawable](#drawable)
    - **`row/`**
      - `author`, `background`, `favorite`, `name` → [Drawable](#drawable)
- **`context-menu/`**
  - `background`, `button`, `divider`, `knob`, `radio-button`, `small-button`, `title`, `vertical-divider` → [Drawable](#drawable)
- **`import-file/`**
  - `background`, `foreground` → [Drawable](#drawable)
  - **`config/`**
    - `done`, `frame-size`, `import-type`, `interpolate`, `overlap`, `stereo-type`, `tabs` → [Drawable](#drawable)
- **`licencing/`**
  - `activate-licence-button`, `background` → [Drawable](#drawable)
- **`parameter-modulation-tooltip/`**
  - `background` → [Drawable](#drawable)
  - `edit-value-popup` → [Text Area](#text-area)
  - `show-value-tooltip` → [Value](#value)
  - **`tooltip/`**
    - `background` → [Drawable](#drawable)
    - `text-color` → [Brush](#brush)
- **`piano/`**
  - `black-key`, `white-key` → [Drawable](#drawable)
- **`save-to-library-view/`**
  - `abort`, `background`, `folder`, `foreground`, `save` → [Drawable](#drawable)
  - `author`, `name` → [Text Area](#text-area)
  - **`error-popup/`**
    - `background`, `cancel`, `foreground`, `okay` → [Drawable](#drawable)
    - `line-1`, `line-2` → [Text Area](#text-area)
- **`spekpal/`**
  - `shadow` → [Drawable](#drawable)
  - **`sign/`**
    - `background`, `foreground` → [Drawable](#drawable)
  - **`visuals/`**
    - `front`, `holding-left`, `holding-right`, `left`, `right` → [Drawable](#drawable)
    - **`animation/`**
      - `blink`, `light`, `power`, `wave` → [Drawable](#drawable)
