hover.css makes use of some hacks to improve the appearance of effects. You should be fine to keep these hacks as they are, but it may be possible you don't need them either. A description of each hack follows.

## Font Smoothing

To improve the appearance of fonts, they are smoothed in various browsers using the following CSS:

```css
-webkit-backface-visibility: hidden;
backface-visibility: hidden;
-moz-osx-font-smoothing: grayscale;
```

## Enable Hardware Acceleration

As many hover.css effects rely on CSS3 transforms, hardware acceleration is enabled using the following:

```css
transform: translateZ(0);
```

With this line of CSS, hardware acceleration is enabled on many mobile/tablet devices. This will improve the performance of a transition effect, as well as prevent other elements around the one transitioning from moving.

## Improve Anti Alias

On many mobile/tablet devices, using transforms can cause a thin line to be drawn around an element. To improve appearance of these elements, a transparent box-shadow is applied using the following CSS:

```css
box-shadow: 0 0 1px rgba(0, 0, 0, 0);
```

When `box-shadow` is used as a part of a hover.css effect, this hack is applied as a secondary `box-shadow`, in the `.hvr-border-fade` effect for example:

```css
.hvr-border-fade {
  box-shadow: inset 0 0 0 4px #ececec,
              0 0 1px rgba(0, 0, 0, 0);
}
```