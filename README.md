<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DC Seguridad y Tecnología</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .whatsapp-button {
            transition: transform 0.2s ease-in-out;
        }
        .whatsapp-button:hover {
            transform: scale(1.05);
        }
    </style>
</head>
<body class="bg-gray-100 text-gray-800">

    <!-- Encabezado y navegación -->
    <header class="bg-white shadow-md p-4 sticky top-0 z-50">
        <div class="container mx-auto flex justify-between items-center">
            <div class="flex items-center space-x-4">
                <img src="https://placehold.co/80x80/2962FF/ffffff?text=DC" alt="Logo de la empresa DC" class="rounded-full w-20 h-20">
                <h1 class="text-3xl font-bold text-gray-900">DC Seguridad y Tecnología</h1>
            </div>
            <nav>
                <a href="#servicios" class="text-lg font-medium text-gray-700 hover:text-blue-600 px-4 py-2 rounded-full transition-colors duration-200">Servicios</a>
                <a href="#nosotros" class="text-lg font-medium text-gray-700 hover:text-blue-600 px-4 py-2 rounded-full transition-colors duration-200">Nosotros</a>
                <a href="#contacto" class="text-lg font-medium text-gray-700 hover:text-blue-600 px-4 py-2 rounded-full transition-colors duration-200">Contacto</a>
            </nav>
        </div>
    </header>

    <!-- Sección principal -->
    <main>
        <div class="relative w-full h-96 overflow-hidden">
            <!-- Imagen de fondo -->
            <img src="https://placehold.co/1920x400/2653B3/ffffff?text=Seguridad+y+Tecnología" alt="Banner de seguridad y tecnología" class="absolute inset-0 w-full h-full object-cover">
            <div class="absolute inset-0 bg-black bg-opacity-50 flex items-center justify-center">
                <div class="text-center text-white p-6 rounded-lg">
                    <h2 class="text-5xl font-extrabold mb-4 animate-fade-in-down">Soluciones Integrales en Seguridad y Telecomunicaciones</h2>
                    <p class="text-xl font-medium mb-8 animate-fade-in-up">Proporcionando tranquilidad y conectividad con 15 años de experiencia.</p>
                    <a href="#contacto" class="bg-blue-600 text-white font-bold py-3 px-8 rounded-full shadow-lg hover:bg-blue-700 transition-colors duration-200 whatsapp-button">
                        ¡Agenda tu cita!
                    </a>
                </div>
            </div>
        </div>

        <!-- Sección de servicios -->
        <section id="servicios" class="container mx-auto p-8 mt-12 bg-white rounded-lg shadow-md">
            <h3 class="text-4xl font-bold text-gray-900 text-center mb-8">Nuestros Servicios</h3>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 text-center">
                <!-- Servicio 1: Cámaras de Seguridad -->
                <a href="#galeria-camaras" class="block bg-gray-50 p-6 rounded-lg shadow-sm hover:shadow-lg transition-shadow duration-200">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16 mx-auto mb-4 text-blue-600" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M12 12c-2.21 0-4-1.79-4-4s1.79-4 4-4 4 1.79 4 4-1.79 4-4 4zm0 2c2.67 0 8 1.34 8 4v2H4v-2c0-2.66 5.33-4 8-4zm0-10c-3.31 0-6 2.69-6 6s2.69 6 6 6 6-2.69 6-6-2.69-6-6-6z"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-gray-900 mb-2">Cámaras de Seguridad</h4>
                    <p class="text-gray-600">Instalación y configuración de sistemas de videovigilancia de alta definición.</p>
                </a>
                <!-- Servicio 2: Sistemas de Alarma -->
                <a href="#galeria-alarmas" class="block bg-gray-50 p-6 rounded-lg shadow-sm hover:shadow-lg transition-shadow duration-200">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16 mx-auto mb-4 text-blue-600" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M12 21c-.55 0-1-.45-1-1v-2c0-.55.45-1 1-1s1 .45 1 1v2c0 .55-.45 1-1 1zm-4.5-4c0 .83.67 1.5 1.5 1.5h8c.83 0 1.5-.67 1.5-1.5V10c0-2.76-2.24-5-5-5-2.76 0-5 2.24-5 5v7zm0-7c0-1.66 1.34-3 3-3s3 1.34 3 3v7c0 1.66-1.34 3-3 3s-3-1.34-3-3V10zM12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8zm-1-12h2v6h-2z"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-gray-900 mb-2">Sistemas de Alarma</h4>
                    <p class="text-gray-600">Protección para domicilios y empresas con tecnología de punta.</p>
                </a>
                <!-- Servicio 3: Cercos Eléctricos -->
                <a href="#galeria-cercos" class="block bg-gray-50 p-6 rounded-lg shadow-sm hover:shadow-lg transition-shadow duration-200">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16 mx-auto mb-4 text-blue-600" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M12 2c-3.31 0-6 2.69-6 6s2.69 6 6 6 6-2.69 6-6-2.69-6-6-6zm0 10c-1.1 0-2-.9-2-2s.9-2 2-2 2 .9 2 2-.9 2-2 2zm0 4c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-gray-900 mb-2">Cercos Eléctricos</h4>
                    <p class="text-gray-600">Soluciones perimetrales para una seguridad robusta y disuasiva.</p>
                </a>
                <!-- Servicio 4: Controles de Acceso -->
                <a href="#galeria-acceso" class="block bg-gray-50 p-6 rounded-lg shadow-sm hover:shadow-lg transition-shadow duration-200">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16 mx-auto mb-4 text-blue-600" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M18 8h-1V6c0-2.76-2.24-5-5-5S7 3.24 7 6v2H6c-1.1 0-2 .9-2 2v10c0 1.1.9 2 2 2h12c1.1 0 2-.9 2-2V10c0-1.1-.9-2-2-2zm-6 9c-1.1 0-2-.9-2-2s.9-2 2-2 2 .9 2 2-.9 2-2 2zm3.9-9H8.1V6c0-2.16 1.74-3.9 3.9-3.9s3.9 1.74 3.9 3.9v2z"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-gray-900 mb-2">Controles de Acceso</h4>
                    <p class="text-gray-600">Sistemas inteligentes para el control de entrada y salida de personal.</p>
                </a>
                <!-- Servicio 5: Cableado Estructurado -->
                <a href="#galeria-cableado" class="block bg-gray-50 p-6 rounded-lg shadow-sm hover:shadow-lg transition-shadow duration-200">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16 mx-auto mb-4 text-blue-600" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M19 14h-6v-2h6v2zm2-4h-8V8h8v2zm-2 8H7v-2h12v2zm-2.5-12.5V3H7v2.5h-2V7h14V5.5h-2zm-12.5 11h2v-2H5v2zM12 21c-2.76 0-5-2.24-5-5s2.24-5 5-5 5 2.24 5 5-2.24 5-5 5z"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-gray-900 mb-2">Cableado Estructurado</h4>
                    <p class="text-gray-600">Infraestructura de red de alta calidad para empresas y oficinas.</p>
                </a>
                <!-- Servicio 6: Fibra Óptica -->
                <a href="#galeria-fibra" class="block bg-gray-50 p-6 rounded-lg shadow-sm hover:shadow-lg transition-shadow duration-200">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16 mx-auto mb-4 text-blue-600" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M12 2c-4.41 0-8 3.59-8 8s3.59 8 8 8 8-3.59 8-8-3.59-8-8-8zm-1 14h2v2h-2zm-3-4h2v2h-2zm6-4h2v2h-2zm-4-4h2v2h-2zm-4 4h2v2h-2zm-2-4h2v2h-2zm12 4h2v2h-2zM4.1 4.1C1.5 6.7 0 9.8 0 12c0 3.32 1.5 6.3 4.1 8.9L12 12 4.1 4.1zM12 22c5.52 0 10-4.48 10-10 0-3.32-1.5-6.3-4.1-8.9L12 12l7.9 7.9c-2.6 2.6-5.7 4.1-8.9 4.1z"/>
                    </svg>
                    <h4 class="text-2xl font-bold text-gray-900 mb-2">Fibra Óptica</h4>
                    <p class="text-gray-600">Instalación y mantenimiento de redes de fibra óptica para una conexión ultra-rápida.</p>
                </a>
            </div>
        </section>

        <!-- Secciones de Galerías de Fotos -->
        <!-- Galería: Cámaras de Seguridad -->
        <section id="galeria-camaras" class="container mx-auto p-8 mt-12">
            <h3 class="text-4xl font-bold text-gray-900 text-center mb-8">Galería: Cámaras de Seguridad</h3>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <img src="https://placehold.co/400x300/a3e635/ffffff?text=Cámara+Exterior" alt="Imagen de cámara de seguridad exterior" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/a3e635/ffffff?text=Cámara+Interior" alt="Imagen de cámara de seguridad interior" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/a3e635/ffffff?text=DVR" alt="Imagen de DVR para videovigilancia" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/a3e635/ffffff?text=Instalación" alt="Imagen de instalación de cámaras" class="rounded-lg shadow-md">
            </div>
            <div class="text-center mt-8">
                <a href="#servicios" class="text-lg font-medium text-blue-600 hover:text-blue-800 transition-colors duration-200">← Volver a Servicios</a>
            </div>
        </section>

        <!-- Galería: Sistemas de Alarma -->
        <section id="galeria-alarmas" class="container mx-auto p-8 mt-12">
            <h3 class="text-4xl font-bold text-gray-900 text-center mb-8">Galería: Sistemas de Alarma</h3>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <img src="https://placehold.co/400x300/fde047/ffffff?text=Panel+de+Alarma" alt="Imagen de panel de control de alarma" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/fde047/ffffff?text=Sensor+de+Movimiento" alt="Imagen de sensor de movimiento" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/fde047/ffffff?text=Sensor+Magnético" alt="Imagen de sensor magnético para puertas/ventanas" class="rounded-lg shadow-md">
            </div>
            <div class="text-center mt-8">
                <a href="#servicios" class="text-lg font-medium text-blue-600 hover:text-blue-800 transition-colors duration-200">← Volver a Servicios</a>
            </div>
        </section>

        <!-- Galería: Cercos Eléctricos -->
        <section id="galeria-cercos" class="container mx-auto p-8 mt-12">
            <h3 class="text-4xl font-bold text-gray-900 text-center mb-8">Galería: Cercos Eléctricos</h3>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <img src="https://placehold.co/400x300/ef4444/ffffff?text=Cerco+Instalado" alt="Imagen de cerco eléctrico instalado" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/ef4444/ffffff?text=Aisladores" alt="Imagen de aisladores y componentes del cerco" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/ef4444/ffffff?text=Letreros+de+Advertencia" alt="Imagen de letreros de advertencia" class="rounded-lg shadow-md">
            </div>
            <div class="text-center mt-8">
                <a href="#servicios" class="text-lg font-medium text-blue-600 hover:text-blue-800 transition-colors duration-200">← Volver a Servicios</a>
            </div>
        </section>

        <!-- Galería: Controles de Acceso -->
        <section id="galeria-acceso" class="container mx-auto p-8 mt-12">
            <h3 class="text-4xl font-bold text-gray-900 text-center mb-8">Galería: Controles de Acceso</h3>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <img src="https://placehold.co/400x300/8b5cf6/ffffff?text=Lector+de+Huella" alt="Imagen de lector de huella dactilar" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/8b5cf6/ffffff?text=Teclado+de+Acceso" alt="Imagen de teclado de acceso" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/8b5cf6/ffffff?text=Torniquete" alt="Imagen de torniquete para control de acceso" class="rounded-lg shadow-md">
            </div>
            <div class="text-center mt-8">
                <a href="#servicios" class="text-lg font-medium text-blue-600 hover:text-blue-800 transition-colors duration-200">← Volver a Servicios</a>
            </div>
        </section>

        <!-- Galería: Cableado Estructurado -->
        <section id="galeria-cableado" class="container mx-auto p-8 mt-12">
            <h3 class="text-4xl font-bold text-gray-900 text-center mb-8">Galería: Cableado Estructurado</h3>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <img src="https://placehold.co/400x300/38bdf8/ffffff?text=Rack+de+Servidores" alt="Imagen de rack de servidores y cableado" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/38bdf8/ffffff?text=Puntos+de+Red" alt="Imagen de puntos de red instalados" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/38bdf8/ffffff?text=Panel+de+Conexión" alt="Imagen de panel de conexión (patch panel)" class="rounded-lg shadow-md">
            </div>
            <div class="text-center mt-8">
                <a href="#servicios" class="text-lg font-medium text-blue-600 hover:text-blue-800 transition-colors duration-200">← Volver a Servicios</a>
            </div>
        </section>

        <!-- Galería: Fibra Óptica -->
        <section id="galeria-fibra" class="container mx-auto p-8 mt-12">
            <h3 class="text-4xl font-bold text-gray-900 text-center mb-8">Galería: Fibra Óptica</h3>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <img src="https://placehold.co/400x300/10b981/ffffff?text=Cable+de+Fibra+Óptica" alt="Imagen de cable de fibra óptica" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/10b981/ffffff?text=Fusión+de+Fibra" alt="Imagen de proceso de fusión de fibra" class="rounded-lg shadow-md">
                <img src="https://placehold.co/400x300/10b981/ffffff?text=Instalación+FTTH" alt="Imagen de instalación FTTH (Fiber to the Home)" class="rounded-lg shadow-md">
            </div>
            <div class="text-center mt-8">
                <a href="#servicios" class="text-lg font-medium text-blue-600 hover:text-blue-800 transition-colors duration-200">← Volver a Servicios</a>
            </div>
        </section>

        <!-- Sección Nosotros -->
        <section id="nosotros" class="bg-gray-200 p-8 mt-12">
            <div class="container mx-auto text-center">
                <h3 class="text-4xl font-bold text-gray-900 mb-8">Nuestra Experiencia</h3>
                <p class="text-lg text-gray-700 max-w-3xl mx-auto mb-6">
                    Con más de 15 años de experiencia en el mercado, DC Seguridad y Tecnología es una empresa líder en la instalación y configuración de sistemas de seguridad y telecomunicaciones.
                </p>
                <p class="text-lg text-gray-700 max-w-3xl mx-auto">
                    Nuestra misión es ofrecer soluciones confiables y eficientes, garantizando la tranquilidad y la protección de nuestros clientes, tanto en domicilios como en grandes empresas.
                </p>
            </div>
        </section>

        <!-- Sección de Contacto -->
        <section id="contacto" class="container mx-auto p-8 mt-12 bg-white rounded-lg shadow-md text-center">
            <h3 class="text-4xl font-bold text-gray-900 mb-6">¡Contáctanos!</h3>
            <p class="text-lg text-gray-700 mb-8">
                Estamos listos para ayudarte a proteger lo que más te importa.
                Haz clic en el botón de abajo para agendar una cita por WhatsApp.
            </p>
            <!-- Botón de WhatsApp - Reemplaza '573111234567' con tu número de teléfono -->
            <a id="whatsapp-link" href="#" target="_blank" class="bg-green-500 text-white font-bold text-2xl py-4 px-10 rounded-full shadow-lg hover:bg-green-600 transition-colors duration-200 flex items-center justify-center space-x-4 max-w-xs mx-auto whatsapp-button">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" viewBox="0 0 24 24" fill="currentColor">
                    <path d="M12.04 2.16c-5.46 0-9.91 4.45-9.91 9.91 0 1.95.57 3.8 1.63 5.4l-1.12 4.12 4.2-1.1c1.55.85 3.32 1.3 5.2 1.3 5.46 0 9.91-4.45 9.91-9.91s-4.45-9.91-9.91-9.91zm.04 18.12c-4.43 0-8.03-3.6-8.03-8.03s3.6-8.03 8.03-8.03 8.03 3.6 8.03 8.03-3.6 8.03-8.03 8.03zm3.76-10.74c-.21-.11-1.3-.64-1.5-.72-.2-.08-.34-.12-.48.12-.14.24-.55.72-.67.86-.12.14-.24.16-.44.04-.2-.12-.86-.31-1.64-1.01-.6-.53-1.01-1.19-1.13-1.42-.12-.24-.01-.28.1-.4-.09-.24-.19-.48-.28-.72-.11-.29-.22-.24-.4-.24-.18 0-.39-.02-.6-.02-.21 0-.55.08-.85.42s-.97.97-.97 2.36c0 1.39 1 2.73 1.13 2.91s2.01 3.2 4.88 4.38c2.86 1.18 3.42.82 4.04.77.62-.05 1.57-.65 1.79-1.28s.21-1.17.15-1.28c-.06-.12-.24-.16-.5-.29z"/>
                </svg>
                <span>Chatea con nosotros</span>
            </a>
            <p class="text-sm text-gray-500 mt-4">
                Por favor, asegúrate de que WhatsApp esté instalado en tu dispositivo.
            </p>
        </section>
    </main>

    <!-- Pie de página -->
    <footer class="bg-gray-800 text-white p-6 mt-12 text-center">
        <p>&copy; 2024 DC Seguridad y Tecnología. Todos los derechos reservados.</p>
    </footer>

    <script>
        // Configuración para el botón de WhatsApp
        const whatsappLink = document.getElementById('whatsapp-link');
        
        // Verifica si ya se ha solicitado el número de teléfono para no mostrar el prompt cada vez.
        // En una aplicación real, este número se almacenaría en una base de datos o en un sistema de gestión.
        const storedNumber = localStorage.getItem('whatsappNumber');
        let phoneNumber;

        if (storedNumber) {
            phoneNumber = storedNumber;
        } else {
            phoneNumber = prompt("Por favor, ingresa tu número de WhatsApp con el código de país (ej. 573111234567):");
            if (phoneNumber) {
                localStorage.setItem('whatsappNumber', phoneNumber);
            }
        }
        
        if (phoneNumber) {
            const message = "Hola, me gustaría agendar una cita para cotizar los servicios de seguridad y tecnología.";
            const url = `https://wa.me/${phoneNumber}?text=${encodeURIComponent(message)}`;
            whatsappLink.href = url;
        } else {
            // Si el usuario cancela, el enlace no funcionará. Podríamos mostrar un mensaje.
            whatsappLink.href = "#"; // Evita que se recargue la página
        }

        // Reemplazar la imagen de marcador de posición con el logo subido
        const logo = document.querySelector('header img');
        if (logo) {
            // Reemplaza 'https://placehold.co/80x80/2962FF/ffffff?text=DC' con la URL real de tu logo.
        }
    </script>
</body>
</html>
