**Efekt parallax w wykonaniu tylko CSS bez angażowania JS**

```html
<html>
    <body>
        <div class="circles">
            <div class="circle circle-1"></div>
            <div class="circle circle-2"></div>
            <div class="circle circle-3"></div>
        </div>
    </body>
</html>
```

```css
            body {
                margin: 0;
            }
            .circles {
                perspective: 10px;
                height: 100vh;
                overflow-y: auto;
            }
            .circle {
                position: absolute;
                top: 0;
                right: 0;
                bottom: 0;
                left: 0;
                height: 200px;
                width: 200px;
                border-radius: 100px;
                margin: 30vh 10vh 100vh;
            }
            .circle-1 {
                background-color: black;
                transform: translateZ(0px);
                left: 10%;
            }
            .circle-2 {
                background-color: green;
                transform: translateZ(-10px) scale(2);
                left: -10%;
            }
            .circle-3 {
                background-color: blue;
                transform: translateZ(-5px) scale(1.5);
                left: 10%;
            }
```