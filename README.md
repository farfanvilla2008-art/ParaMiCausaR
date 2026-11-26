<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Un mensaje importante...</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 99%, #fecfef 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            text-align: center;
            overflow: hidden;
        }
        .card {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.15);
            max-width: 400px;
            width: 90%;
        }
        h1 {
            color: #ff4b6e;
            font-size: 24px;
        }
        p {
            color: #555;
            font-size: 16px;
            line-height: 1.5;
        }
        .buttons {
            margin-top: 25px;
            display: flex;
            justify-content: center;
            gap: 15px;
        }
        button {
            padding: 12px 24px;
            font-size: 16px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: transform 0.2s;
        }
        #btnSi {
            background-color: #4CAF50;
            color: white;
        }
        #btnSi:hover {
            transform: scale(1.1);
        }
        #btnNo {
            background-color: #ff4b6e;
            color: white;
            position: relative;
        }
        .hidden {
            display: none;
        }
    </style>
</head>
<body>

    <div class="card" id="preguntaCard">
        <h1>¡Oye! 👀</h1>
        <p>Ya pasaron 3 años... mucho tiempo, ¿no?</p>
        <p><strong>Tú eres mi causa, por favor ya no seas falla</strong> 🥺✌️</p>
        <p>¿Hacemos las paces y nos reímos un rato?</p>
        
        <div class="buttons">
            <button id="btnSi" onclick="aceptar()">Ya, habla pe</button>
            <button id="btnNo" onmouseover="moverBoton()">Sigo molesta</button>
        </div>
    </div>

    <div class="card hidden" id="respuestaCard">
        <h1>¡Esa es mi causa! 🎉😂</h1>
        <p>Sabía que no me ibas a fallar.</p>
        <p>Aquí van unas cuantas verdades para que te acuerdes de mí...</p>
        <!-- Aquí pondremos tus frases y detalles -->
    </div>

    <script>
        function moverBoton() {
            const btnNo = document.getElementById('btnNo');
            const x = Math.random() * (window.innerWidth - btnNo.offsetWidth);
            const y = Math.random() * (window.innerHeight - btnNo.offsetHeight);
            btnNo.style.position = 'absolute';
            btnNo.style.left = `${x}px`;
            btnNo.style.top = `${y}px`;
        }

        function aceptar() {
            document.getElementById('preguntaCard').classList.add('hidden');
            document.getElementById('respuestaCard').classList.remove('hidden');
        }
    </script>

</body>
</html>
