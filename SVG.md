# SVG

## SVG elements

### Squares

```html
<rect width="100" height="100"></rect>
```

#### Rounded squares

By adding **rx** and **ry** to a rectangle you can give it rounded corners

```html
<rect width="100" height="100" rx="20" ry="20"></rect>
```

### Circles

Create a basic circle

```html
<circle cx="50" cy="50" r="5" />
```

**cx** and **cy** define the position of the circle while **r** defines the radius of the circle

#### Ellipse

### Groups

You can group SVG elements using the **g** tag

```html
<g>
  <rect width="100" height="100"></rect>
</g>
```

<svg viewBox="0 0 300 100" xmlns="http://www.w3.org/2000/svg" stroke="red" fill="grey">

  <circle cx="150" cy="50" r="4" />

  </svg>

## Styling SVG

- **fill** - Change the fill colour of a shape
- **stroke** - Changes the colour of a stroke or outside line of a shape
- **stroke-width** - Change the width of a stroke / outside line of a shape
