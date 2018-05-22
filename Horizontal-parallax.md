**Efekt parallax w wykonaniu tylko CSS bez angażowania JS**

```html
<html>
    <body>
        <h1>użyj scrolla</h1>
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
.circles{
  perspective: 10px; // tu się podobno dzieje cała magia
  height: 100vh;
  overflow-y: auto;
}
.circle{
  position: absolute; //wszystkie elementy na absolute
  top: 0; //wyzerowanie ich położenia
  right: 0;
  botom: 0;
  left: 0;
  margin: 30vh 10vh 100vh; //przestrzeń gdzie się będą elementy poruszać
}
.circle-2 {
  background-color: green;
  transform: translateZ(-10px) scale(2);
  left: 30%;
}
```