Add a container within container-fluid. Make sure to set the x-padding of container to 0 to prevent double padding.

```html
<div class="container-fluid full-background" style="background-image: 'background.png'">
  <div class="container px-0">
  </div>
</div>
```

```css
.full-background {
  background-repeat: no-repeat;
  background-position: center;
  -webkit-background-size: cover;
  -moz-background-size: cover;
  -o-background-size: cover;
  background-size: cover;
}
```