_wiki first page_ -
# About why i made this
i made the Code because i wanted to be an Programmer
on Future then plase help me on this!
---
Release V1.0.1
---
HTML Code
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>My Site</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Hello from GitHub Pages!</h1>
  <p id="msg">Click the button:</p>
  <button id="btn">Click me</button>
<h1>GitHub Source Code</h1>
<a href="https://github.com/GitSamuel-us/Simple-Site">GitHub Source Code</a>
  <script src="script.js"></script>
</body>
</html>
```
JavaScript Code
```javascript
document.getElementById('btn').addEventListener('click', () => {
  document.getElementById('msg').textContent = 'You clicked the button - nice!';
});
```
CSS Code
```css
body {
    background-color: aqua;
}

h1 {
    font-family: sans-serif;
}

p {
    font-family: sans-serif;
}

a {
    font-family: sans-serif;
}

button {
    background-color: beige;
    border-color: black;
}
```