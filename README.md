# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 03-12-26
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Canvas Smiley Face</title>
  <style>
    body {
      display: grid;
      min-height: 100vh;
      margin: 0;
      place-items: center;
      background: #f4f7fb;
      font-family: Arial, sans-serif;
    }

    canvas {
      width: min(80vw, 400px);
      height: auto;
    }
  </style>
</head>
<body>
  <canvas id="smiley" width="400" height="400" aria-label="A smiling yellow face"></canvas>

  <script>
    const canvas = document.getElementById("smiley");
    const context = canvas.getContext("2d");

    if (context) {
      // Face
      context.beginPath();
      context.arc(200, 200, 150, 0, Math.PI * 2);
      context.fillStyle = "#ffdf42";
      context.fill();
      context.lineWidth = 6;
      context.strokeStyle = "#292929";
      context.stroke();

      // Eyes
      context.fillStyle = "#292929";
      context.beginPath();
      context.arc(150, 160, 12, 0, Math.PI * 2);
      context.arc(250, 160, 12, 0, Math.PI * 2);
      context.fill();

      // Smile
      context.beginPath();
      context.arc(200, 190, 75, 0.2, Math.PI - 0.2);
      context.lineWidth = 8;
      context.lineCap = "round";
      context.strokeStyle = "#292929";
      context.stroke();
    }
  </script>
</body>
</html>
```


## OUTPUT
<img width="1261" height="637" alt="image" src="https://github.com/user-attachments/assets/5f4e889a-99b8-448b-8cc3-472a2c7cc4b2" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
