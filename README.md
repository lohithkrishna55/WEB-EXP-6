# Ex.06 Design of a Standard Calculator
## Date:08/12/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :

```
index.html:

<html>
    <head>
        <title>CALCULATOR</title>
        <link rel="stylesheet" href="style.css">
        <script src="script.js"></script>
    </head>
        
    <body>
        <div class="nav"><b>
                        &copy; LOHITH KRISHNA S - (26007644)
        </b>
        </div>
        <div class="calculator"> 
        <input type="text" id="display"><br>
  <input type="button" value="7" onclick="press('7')">
  <input type="button" value="8" onclick="press('8')">
  <input type="button" value="9" onclick="press('9')">
  <input type="button" value="+" onclick="press('+')">
  <br>
  <input type="button" value="4" onclick="press('4')">
  <input type="button" value="5" onclick="press('5')">
  <input type="button" value="6" onclick="press('6')">
  <input type="button" value="-" onclick="press('-')">
  <br>
  <input type="button" value="1" onclick="press('1')">
  <input type="button" value="2" onclick="press('2')">
  <input type="button" value="3" onclick="press('3')">
  <input type="button" value="*" onclick="press('*')">
  <br>
  <input type="button" value="AC" onclick="clearDisplay()">
  <input type="button" value="0" onclick="press('0')">
  <input type="button" value="=" onclick="calculate()">
  <input type="button" value="/" onclick="press('/')">
</div>
  
    </body>
</html>

style.css:

body 
{
  text-align: center;
  background-color: rgb(167, 146, 240); 
}
.nav 
{ 
    background-color: rgb(58, 17, 203); 
    border: 10px; 
    width: 100%; 
    padding: 10px; 
    text-align: center; 
    position: fixed; 
    top: 0;
}
.calculator input[type="button"]
{
  width: 52px;
  height: 45px;
  margin: 4px;
  font-size: 18px;
  border-radius: 15px;
  
}
.calculator
{
  
  width: 300px;
  margin: 200px auto;
  padding: 10px;
  border: 5px solid rgb(102, 0, 255);
  text-align: center;
}

script.js:


function press(key) 
{
  document.getElementById("display").value += key;
}

function clearDisplay()
{
  document.getElementById("display").value = "";
}

function calculate() 
{
    var x=document.getElementById("display").value;
    var result=eval(x);
  document.getElementById("display").value=result;
}

```

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot 2026-12-08 105425" src="https://github.com/user-attachments/assets/a7a98cac-4bff-4b28-bd79-51cc53db4a4c" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
