hover.css makes use of some hacks to improve the appearance of effects. You should be fine to keep these hacks as they are, but it may be possible you don't need them either. A description of each hack follows.

## Hide Tap Highlight Colour

In some touch enabled browsers powered by WebKit and Blink (such as Safari for iOS), when an element is clicked, it briefly flashes with a highlight colour. hover.css removes this highlight colour by using a transparent colour, with the following CSS:

```css
-webkit-tap-highlight-color: rgba(0,0,0,0);
```

Remove the above line to re-enable the browser's default highlight colour.

## Enable Hardware Acceleration

As many of hover.css' effects rely on CSS3 transforms, hardware acceleration is enabled using the following:

```css
transform: translateZ(0);
```

With this line of CSS, hardware acceleration is enabled on many mobile/tablet devices. This will improve the performance of a transition effect, as well as prevent other elements around the one transitioning from moving.

## Improve Anti Alias

On many mobile/tablet devices, using transforms can cause a thin line to be drawn around an element. To improve appearance of these elements, a transparent box-shadow is applied using the following CSS:

```css
box-shadow: 0 0 1px rgba(0, 0, 0, 0);
```

When `box-shadow` is used as a part of a hover.css effect, this hack is applied as a secondary `box-shadow`, in the `.border-fade` effect for example:

```css
.border-fade {
  box-shadow: inset 0 0 0 4px #ececec,
              0 0 1px rgba(0, 0, 0, 0);
}
```