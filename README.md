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
            min-height: 100vh;
            margin: 0;
            text-align: center;
            overflow: hidden;
            padding: 15px;
            box-sizing: border-box;
        }
        .card {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.15);
            max-width: 400px;
            width: 90%;
            position: relative;
        }
        h1 {
            color: #ff4b6e;
            font-size: 24px;
            margin-top: 0;
        }
        p {
            color: #555;
            font-size: 16px;
            line-height: 1.5;
        }
        .buttons {
            margin-top: 25px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 12px;
        }
        .row-buttons {
            display: flex;
            justify-content: center;
            gap: 15px;
            width: 100%;
        }
        button {
            padding: 12px 24px;
            font-size: 16px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: transform 0.2s, background-color 0.2s;
        }
        #btnSi, .btn-verde {
            background-color: #4CAF50;
            color: white;
        }
        #btnSi:hover, .btn-verde:hover {
            transform: scale(1.1);
        }
        #btnNo {
            background-color: #ff4b6e;
            color: white;
            position: relative;
            z-index: 10;
        }
        #btnRencor {
            background-color: #6c63ff;
            color: white;
            font-size: 14px;
            width: 90%;
        }
        #btnRencor:hover {
            background-color: #574fd6;
            transform: scale(1.03);
        }
        .frase-rencor {
            background-color: #f8f9fa;
            border-left: 4px solid #6c63ff;
            padding: 15px;
            border-radius: 10px;
            margin: 15px 0;
            font-style: italic;
            color: #333;
            font-size: 15px;
        }
        .contadores {
            margin-top: 25px;
            padding-top: 15px;
            border-top: 1px solid #eee;
            display: flex;
            justify-content: space-around;
            font-size: 12px;
            color: #888;
        }
        .contador-item {
            background: #f5f5f5;
            padding: 6px 12px;
            border-radius: 12px;
        }
        .hidden {
            display: none;
        }
    </style>
</head>
<body>

    <!-- TARJETA 1: PRINCIPAL -->
    <div class="card" id="preguntaCard">
        <h1>¡Oye! 👀</h1>
        <p>Ya pasó... mucho tiempo, ¿no?</p>
        <p><strong>Tu eres mi causa, por favor ya no seas falla</strong> 🥺✌️</p>
        <p>¿Hacemos las paces y nos reímos un rato?</p>
        
        <div class="buttons">
            <div class="row-buttons">
                <button id="btnSi" onclick="aceptar()">Ya, habla ps</button>
                <button id="btnNo" onmouseover="moverBoton()" ontouchstart="moverBoton()">Sigo molesta</button>
            </div>
            
            <button id="btnRencor" onclick="mostrarRencor()">
                Yo sé que tú me odias, pero... 💭
            </button>
        </div>

        <!-- CONTADORES EN LA PÁGINA -->
        <div class="contadores">
            <div class="contador-item">
                👀 Abierto: <strong id="visitasCount">...</strong>
            </div>
            <div class="contador-item">
                🏃‍♂️ Intentos de "No": <strong id="noCount">...</strong>
            </div>
        </div>
    </div>

    <!-- TARJETA 2: RESPUESTA DE DAY -->
    <div class="card hidden" id="respuestaCard">
        <h1>¡Esa es mi Day! 😂</h1>
        <p>Sabía que no me ibas a fallar.</p>
        <p>Vamos desbloqueame ps de mi otro numero yatusa...</p>
    </div>

    <!-- TARJETA 3: MENSAJE DEL RENCOR -->
    <div class="card hidden" id="rencorCard">
        <h1>Un ratito en serio... ✌️</h1>
        <div class="frase-rencor">
            "Yo sé que tú me odias, pero ya pues, deja el rencor. Volvamos a hablarnos y a saber que soy muy diferente al Jeremy que conocías hace mucho tiempo."
        </div>
        <button class="btn-verde" onclick="aceptar()">Ya, habla ps</button>
    </div>

    <script>
        // Claves únicas en ://mileshilliard.com
        const KEY_VISITAS = "paramicausa_day_visitas_2026";
        const KEY_NO = "paramicausa_day_no_2026";
        const KEY_ACEPTO = "paramicausa_day_acepto_2026";

        // 1. Sumar +1 cada vez que abren la página (/hit/)
        fetch(`https://://mileshilliard.com/api/v1/hit/${KEY_VISITAS}`)
            .then(res => res.json())
            .then(data => {
                document.getElementById('visitasCount').innerText = data.value;
            })
            .catch(() => {
                document.getElementById('visitasCount').innerText = "1";
            });

        // 2. Consultar cuántos intentos lleva el botón "Sigo molesta" (/get/)
        fetch(`https://://mileshilliard.com/api/v1/get/${KEY_NO}`)
            .then(res => res.json())
            .then(data => {
                document.getElementById('noCount').innerText = data.value || 0;
            })
            .catch(() => {
                document.getElementById('noCount').innerText = "0";
            });

        // 3. Mover botón y sumar +1 cada vez que intenta darle clic
        function moverBoton() {
            const btnNo = document.getElementById('btnNo');
            const maxX = window.innerWidth - btnNo.offsetWidth - 20;
            const maxY = window.innerHeight - btnNo.offsetHeight - 20;
            
            const x = Math.max(10, Math.random() * maxX);
            const y = Math.max(10, Math.random() * maxY);
            
            btnNo.style.position = 'fixed';
            btnNo.style.left = `${x}px`;
            btnNo.style.top = `${y}px`;

            fetch(`https://://mileshilliard.com/api/v1/hit/${KEY_NO}`)
                .then(res => res.json())
                .then(data => {
                    document.getElementById('noCount').innerText = data.value;
                });
        }

        // 4. Cuando presiona "Ya, habla ps" (suma +1 en secreto a KEY_ACEPTO)
        function aceptar() {
            document.getElementById('preguntaCard').classList.add('hidden');
            document.getElementById('rencorCard').classList.add('hidden');
            document.getElementById('respuestaCard').classList.remove('hidden');
            document.getElementById('btnNo').style.display = 'none';

            fetch(`https://://mileshilliard.com/api/v1/hit/${KEY_ACEPTO}`);
        }

        // 5. Mostrar la tarjeta del mensaje del rencor
        function mostrarRencor() {
            document.getElementById('preguntaCard').classList.add('hidden');
            document.getElementById('rencorCard').classList.remove('hidden');
            document.getElementById('btnNo').style.display = 'none';
        }
    </script>

</body>
</html>
