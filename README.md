# operation-ghostbite
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Operation GhostByte - Station 1</title>

<style>
body{
    background:#000;
    color:#00ff66;
    font-family:Consolas, monospace;
    max-width:800px;
    margin:auto;
    padding:20px;
}

.box{
    border:2px solid #00ff66;
    padding:20px;
    margin-top:20px;
}

h1{
    text-align:center;
    text-shadow:0 0 10px #00ff66;
}

input{
    background:black;
    color:#00ff66;
    border:1px solid #00ff66;
    padding:10px;
    width:200px;
}

button{
    background:#00ff66;
    color:black;
    border:none;
    padding:10px 20px;
    cursor:pointer;
}

.success{
    color:#00ff66;
    font-size:20px;
}

.fail{
    color:red;
}
</style>
</head>

<body>

<h1>OPERATION GHOSTBYTE</h1>

<div class="box">

<h2>Zugriff gewährt</h2>

<p>
Agenten,
</p>

<p>
Der Hacker GHOSTBYTE hat das Sicherheitsnetz von Rutesheim infiltriert.
</p>

<p>
Um den ersten Schlüssel zu erhalten, müsst ihr diesen Code entschlüsseln.
</p>

<h2>8 - 1 - 3 - 11</h2>

<p>Hinweis: A=1, B=2, C=3 ...</p>

<input id="answer" placeholder="Lösung eingeben">
<button onclick="check()">Prüfen</button>

<p id="result"></p>

</div>

<script>
function check(){

let answer =
document.getElementById("answer")
.value
.toUpperCase()
.trim();

if(answer === "HACK")
{
document.getElementById("result").innerHTML =
"<span class='success'>✓ Zugriff freigegeben<br><br>Codefragment: A</span>";
}
else
{
document.getElementById("result").innerHTML =
"<span class='fail'>✗ Falscher Code</span>";
}
}
</script>

</body>
</html>
