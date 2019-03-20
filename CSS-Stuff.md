## Fontfaces & Weights

```css
body {
    font-family: 'Open Sans', 'Noto Sans KR', sans-serif !important;
}

.font-weight-light {
    font-weight: 400 !important;
}

.font-weight-thin {
    font-weight: 300 !important;
}

@media (min-width: 576px) {
    .font-weight-light {
        font-weight: 300 !important;
    }

    .font-weight-thin {
        font-weight: 100!important;
    }
}
```

## Font Size

```css
html {
    font-size: 14px;
}

.t-16 {
    font-size: 16px;
}

@media (min-width: 576px) {
    html {
        font-size: 15px;
    }
}

@media (min-width: 768px) {
    html {
        font-size: 16px;
    }

    .t-16 {
        font-size: 1rem;
    }
}

@media (min-width: 1200px) {
    html {
        font-size: 18px;
    }
}
```

## Prevent Image Copy
```
img {
    -webkit-user-select: none;
    -khtml-user-select: none;
    -moz-user-select: none;
    -o-user-select: none;
    user-select: none;
    -webkit-user-drag: none;
    -khtml-user-drag: none;
    -moz-user-drag: none;
    -o-user-drag: none;
    user-drag: none;
}
```

## Boostrap Extensions
```
.bg-black {
    background: black !important;
}

.vh-25 {
    height: 25vh;
}

.vh-50 {
    height: 50vh;
}

.vh-75 {
    height: 75vh;
}

.vh-100 {
    height: 100vh;
}

.text-888 {
    color: #888;
}

.text-444 {
    color: #444;
}

.text-222 {
    color: #222;
}
```