Welcome to the Nando-Service- <!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nando Service – Taller Mecánico</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #f2f2f2;
            color: #222;
        }

        header {
            background: linear-gradient(to right, #0a1a2a, #1f3b57);
            color: white;
            padding: 80px 20px;
            text-align: center;
        }

        header h1 {
            font-size: 3rem;
            margin-bottom: 10px;
        }

        header p {
            font-size: 1.2rem;
            opacity: 0.9;
        }

        .btn {
            display: inline-block;
            margin: 10px;
            padding: 12px 25px;
            background-color: #ff9f1c;
            color: #222;
            font-weight: bold;
            text-decoration: none;
            border-radius: 8px;
        }

        .section {
            padding: 60px 20px;
            max-width: 1000px;
            margin: auto;
        }

        .section h2 {
            text-align: center;
            font-size: 2.2rem;
            margin-bottom: 20px;
            color: #0a1a2a;
        }

        .services {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .card {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 3px 10px rgba(0,0,0,0.15);
        }

        .reviews {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .review {
            background: white;
            padding: 18px;
            border-radius: 10px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            font-style: italic;
        }

        footer {
            background-color: #0a1a2a;
            color: white;
            text-align: center;
            padding: 30px;
            margin-top: 40px;
        }

        iframe {
            width: 100%;
            height: 350px;
            border: none;
            border-radius: 10px;
        }
    </style>
</head>

<body>

    <!-- HERO -->
    <header>
        <h1>Nando Service</h1>
        <p>Taller mecánico integral – Atención rápida, honesta y eficaz</p>
        <a href="tel:01132192349" class="btn">Llamar Ahora</a>
        <a href="#ubicacion" class="btn">Cómo Llegar</a>
    </header>

    <!-- SOBRE NOSOTROS -->
    <section class="section">
        <h2>Sobre Nosotros</h2>
        <p style="text-align:center; max-width:800px; margin:auto;">
            En <strong>Nando Service</strong> contamos con amplia experiencia en el mantenimiento y reparación de autos 
            y camionetas. Nos reconocen por nuestra <strong>honestidad, responsabilidad</strong> y la calidad de nuestro trabajo.
            Brindamos atención personalizada, diagnósticos precisos y soluciones rápidas para que vuelvas a la ruta con total seguridad.
        </p>
    </section>

    <!-- SERVICIOS -->
    <section class="section">
        <h2>Servicios</h2>

        <div class="services">
            <div class="card">
                <h3>Frenos</h3>
                <p>Cambio de pastillas de freno, revisión completa y mantenimiento preventivo.</p>
            </div>
            <div class="card">
                <h3>Suspensión</h3>
                <p>Reemplazo de amortiguadores y ajuste general de la suspensión.</p>
            </div>
            <div class="card">
                <h3>Embrague</h3>
                <p>Reparación y ajuste de sistemas de embrague. Rápido y eficaz.</p>
            </div>
            <div class="card">
                <h3>Mantenimiento General</h3>
                <p>Mecánica ligera, ajustes, revisión integral y reparación de fallas.</p>
            </div>
            <div class="card">
                <h3>Revisión antes de viajar</h3>
                <p>Control completo de seguridad para que manejes sin preocupaciones.</p>
            </div>
        </div>
    </section>

    <!-- RESEÑAS -->
    <section class="section">
        <h2>Opiniones de Clientes</h2>
        <div class="reviews">
            <div class="review">"Excelente atención, buena mano de obra, rápidos y eficaces."</div>
            <div class="review">"Atendido por gente honesta, confiable y responsable."</div>
            <div class="review">"Atienden sábado temprano, eso está más que bien."</div>
            <div class="review">"Resolutivos, en el día me solucionaron un problema en el embrague."</div>
        </div>
    </section>

    <!-- UBICACION -->
    <section class="section" id="ubicacion">
        <h2>Ubicación y Contacto</h2>

        <p style="text-align:center;">
            📍 <strong>Berón de Astrada 2028, Ramos Mejía, Buenos Aires</strong><br>
            ☎️ <strong>011 3219-2349</strong><br>
            🕘 <strong>Abierto desde las 8:00 AM</strong>
        </p>

        <iframe 
            src="https://www.google.com/maps?q=Berón%20de%20Astrada%202028%20Ramos%20Mejía&output=embed">
        </iframe>
    </section>

    <footer>
        © 2024 Nando Service – Taller Mecánico. Todos los derechos reservados.
    </footer>

</body>
</html>
