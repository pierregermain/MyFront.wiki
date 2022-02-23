```
// ---------------
// Full width hack
// ---------------
// Improve Layout Builder UI
.layout.layout-builder__layout {
  &.section-is-fullwidth {
    width: 96.4vw;
    position: relative;
    margin-left: -48.2vw;
    margin-top: 1rem;
    left: 50%;
  }
}
// Layout Fixes
.layout:not(.layout-builder__layout) {
  &.section-is-fullwidth {
    padding-top: 1rem;
    width: 100vw;
    position: relative;
    margin-left: -50vw;
    margin-top: 2rem;
    left: 50%;
    justify-content: center;
  }
}

```

Breakpoints

```
$grid-breakpoints: (
  xs: 0,
  sm: 576px,
  md: 768px,
  lg: 1024px,
  xl: 1200px,
  xll: 1348px,
  xxl: 1400px
);
```


Media queries

```
// Desktop
@include media-breakpoint-between(lg,xll) {
}
// Tablet
@include media-breakpoint-down(lg) {
}
@include media-breakpoint-down(md) {
}
// Mobile
@include media-breakpoint-down(sm) {
}


```

# Mantener proporciones de las imágenes con zoom a la parte derecha de la imagen

```
img {
  min-height: 300px;
  object-fit: cover;
  object-position: 100% 50%;
}
```


