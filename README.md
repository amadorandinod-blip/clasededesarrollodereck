[Index.html](https://github.com/user-attachments/files/28570380/Index.html)
# clasededesarrollodereck<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Reloj Digital</title>

    <style>
        body{
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: black;
            font-family: Arial, sans-serif;
        }

        .reloj{
            color: #00ffcc;
            font-size: 80px;
            border: 5px solid #00ffcc;
            padding: 20px 40px;
            border-radius: 20px;
            box-shadow: 0 0 20px #00ffcc;
        }
    </style>
</head>
<body>

    <div class="reloj" id="reloj">
        00:00:00
    </div>

    <script>
        function actualizarReloj() {
            const ahora = new Date();

            let horas = ahora.getHours();
            let minutos = ahora.getMinutes();
            let segundos = ahora.getSeconds();

            horas = horas < 10 ? "0" + horas : horas;
            minutos = minutos < 10 ? "0" + minutos : minutos;
            segundos = segundos < 10 ? "0" + segundos : segundos;

            const horaActual = horas + ":" + minutos + ":" + segundos;

            document.getElementById("reloj").innerHTML = horaActual;
        }

        setInterval(actualizarReloj, 1000);

        actualizarReloj();
    </script>

</body>
</html>
