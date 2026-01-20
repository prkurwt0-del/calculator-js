# calculator-js
A simple calculator built using JavaScript, HTML, and CSS
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<style>
 body {font-family: Arial;
padding: 20px; }
#calculator {width: 220px;}
input {width: 210px; height: 30px; font-size: 16px;
margin-bottom:5px; text-align: right; }
button {width: 50px; height: 50px; margin: 2px; font-size: 18px;}
</style>
<body>
    <h2>Full Calculator</h2>

    <div id="calculator">
        <input type="text" id="display" disabled>
        <br>
        <button class="num">7</button>
        <button class="num">8</button>
        <button class="num">9</button>
        <button class="op">/</button><br>

        <button class="num">4</button>
        <button class="num">5</button>
        <button class="num">6</button>
        <button class="op">*</button><br>

        <button class="num">1</button>
        <button class="num">2</button>
        <button class="num">3</button>
        <button class="op">-</button><br>

        <button class="num">0</button>
        <button class="num">.</button>
        <button id="clear">C</button>
        <button class="op">+</button><br>

        <button id="equals" style="width: 210px;">=</button>
    </div>
</body>
    <script>
        let display = 
        document.getElementById("display");
        let nums = 
        document.querySelectorAll(".num");
        let ops = 
        document.querySelectorAll(".op");
        let clear = 
        document.getElementById("clear");
        let equals = 
        document.getElementById("equals");

        let current = "";
        let operator = "";
        let previous = "";

// number buttons
        nums.forEach(num => {
            num.addEventListener("click", function() {
                current += num.innerText;
                display.value = current;
            });
        });

// operator buttons
        ops.forEach(op => {
            op.addEventListener("click", function() {
                if (current === "") return;
                if(previous  !== "") {
                    calculate();
                }else{
                    previous = current;
                }
                operator = op.innerText;
                current = "";
            });
        });

//  clear button
      clear.addEventListener("click",function() {
        current = "";
        previous = "";
        operator = "";
        display.value = "";
      });

 // equals button 
       equals.addEventListener("click",function() {
        if(current === ""|| previous === ""|| operator === "")  return;
        calculate();
       });

// calculate function
         function calculate( ) {
            let result = 0;
            let a = Number(previous);
            let b = Number(current);

            if(operator === "+") result = a + b;
            if(operator === "-") result = a - b;
            if(operator === "*") result = a * b;
            if(operator === "/") result = a / b;

            display.value = result;

            previous = result.toString();
            current = "";
            operator = "";
         }
    </script>
</body>
</html>
