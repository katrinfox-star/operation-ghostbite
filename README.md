# operation-ghostbite
[test.html](https://github.com/user-attachments/files/35889032/test.html)
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Operation GhostByte</title>

<style>

body{
    margin:0;
    background:#000;
    color:#00ff66;
    font-family:Consolas, monospace;
}

.container{
    max-width:800px;
    margin:auto;
    padding:20px;
}

.card{
    border:2px solid #00ff66;
    padding:20px;
    margin-top:20px;
    box-shadow:0 0 15px #00ff66;
}

h1,h2{
    text-align:center;
}

button{
    background:#00ff66;
    color:black;
    font-weight:bold;
    border:none;
    padding:10px 20px;
    cursor:pointer;
    margin-left:10px;
}

input{
    width:220px;
    padding:10px;
    background:black;
    color:#00ff66;
    border:1px solid #00ff66;
}

.hidden{
    display:none;
}

.success{
    color:#00ff66;
    font-size:20px;
}

.error{
    color:red;
}

</style>

</head>

<body>

<div class="container">

<h1>🕵️ OPERATION GHOSTBYTE</h1>

<div class="card">

<h2>ZUGRIFF HERGESTELLT</h2>

<p>
Agenten,
</p>

<p>
Der Hacker <strong>GhostByte</strong> hat das Netzwerk von Rutesheim infiltriert.
</p>

<p>
Um den ersten Sicherheitscode zu erhalten, müsst ihr das Passwort entschlüsseln.
</p>

<h2>8 - 1 - 3 - 11</h2>

<p>
Hinweis:
A = 1, B = 2, C = 3 ...
</p>

<input id="answer" placeholder="Passwort eingeben">

<button onclick="checkAnswer()">
Prüfen
</button>

<p id="result"></p>

</div>

<div id="nextMission" class="card hidden">

<h2>✅ ZUGRIFF FREIGEGEBEN</h2>

<p>
Hervorragend gearbeitet Agenten!
</p>

<p>
Ihr habt das erste Codefragment gesichert:
</p>

<h1>A</h1>

<p>
Notiert dieses Fragment auf eurem Laufzettel.
</p>

<p>
Der nächste Hinweis wartet an Station 2.
</p>

</div>

</div>

<script>

function checkAnswer()
{
    let answer =
        document.getElementById("answer")
        .value
        .trim()
        .toUpperCase();

    if(answer === "HACK")
    {
        document.getElementById("result").innerHTML =
            "<span class='success'>✓ RICHTIG!</span>";

        document.getElementById("nextMission")
            .classList.remove("hidden");
    }
    else
    {
        document.getElementById("result").innerHTML =
            "<span class='error'>✗ Falscher Code. Versucht es erneut.</span>";
    }
}

</script>

</body>
</html>
