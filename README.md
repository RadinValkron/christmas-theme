# 🎄 Christmas Theme

A festive Christmas overlay for websites, built with vanilla JavaScript and CSS.

Add animated snowfall, colorful lights, a flying Santa sleigh, and a decorative snowman scene to your website.

## Features

- Animated snowfall using Canvas
- Twinkling Christmas lights
- Flying Santa sleigh
- Snowman, Christmas tree, and gifts
- Toggle button with saved preference
- Responsive styling
- Support for prefers-reduced-motion
- Decorations hidden when printing
- No external dependencies

## Installation

Copy christmas.css and christmas.js into your project.

Add the stylesheet inside <head>:

```html
<link rel="stylesheet" href="./christmas.css">
```

Add the script before </body>:

```html
<script src="./christmas.js"></script>
```

Adjust the file paths to match your project structure.

## Configuration

Edit the config object near the top of christmas.js:

```js
const config = {
  enabled: true,
  flakes: 85,
  lights: true,
  santa: true,
  snowman: true
};
```

| Option | Description |
| --- | --- |
| enabled | Enable or disable the entire theme |
| flakes | Snowflake count; capped at 35 on screens narrower than 600px |
| lights | Show the decorative lights |
| santa | Show the flying Santa sleigh |
| snowman | Show the snowman, tree, and gifts |

## Behavior

- The toggle button saves the visitor's preference in localStorage when available.
- Snowfall pauses while the browser tab is hidden.
- Reduced-motion preferences disable snowfall, sleigh movement, and light animations.
- The theme initializes only in the top-level page, not inside iframes.
- Decorations allow clicks to pass through; the toggle button remains interactive.

## Built with

- HTML Canvas
- CSS animations
- Vanilla JavaScript
- Inline SVG
