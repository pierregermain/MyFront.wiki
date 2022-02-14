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


// & Desktop
@include media-breakpoint-between(sm,xll) {
}

// & tablet
@include media-breakpoint-down(sm) {
}

// & Mobile
@include media-breakpoint-down(md) {
}
```

Media queries

```
//Media queries
$grid-breakpoints: (
  sm: 576px,
  md: 768px,
  lg: 1024px,
  xll: 1348px
);

```