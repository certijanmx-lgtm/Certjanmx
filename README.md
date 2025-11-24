<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CertiJan Consultoría ISO</title>

    <style>
        body { font-family: Arial; margin: 0; padding: 0; background: #f6f6f6; }

        header { background: #002b5b; color: white; padding: 20px; text-align: center; }

        .carrusel {
            width: 100%;
            height: 260px;
            overflow: hidden;
            position: relative;
        }

        .carrusel img {
            width: 100%;
            height: 260px;
            object-fit: cover;
            position: absolute;
            animation: deslizar 12s infinite;
        }

        .carrusel img:nth-child(2) { animation-delay: 4s; }
        .carrusel img:nth-child(3) { animation-delay: 8s; }

        @keyframes deslizar {
            0% { opacity: 0; }
            10% { opacity: 1; }
            30% { opacity: 1; }
            40% { opacity: 0; }
            100% { opacity: 0; }
        }

        section { padding: 20px; }
    </style>
</head>

<body>

<header>
    <h1>CERTIJAN CONSULTORÍA ISO</h1>
    <p>Implementación • Auditorías • Capacitación</p>
</header>

<!-- Carrusel automático -->
<div class="carrusel">
    <img src="https://picsum.photos/800/400?1">
    <img src="
