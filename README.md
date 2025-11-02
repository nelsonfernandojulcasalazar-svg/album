<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Álbum Interactivo de Lambayeque</title>
    
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Chart.js CDN (Incluido como requisito, aunque no se usa en esta versión) -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    
    <!-- Google Fonts (Inter) -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #FFFBEB; /* bg-amber-50 */
        }

        /* Estilo para la pestaña de navegación activa */
        .nav-btn.active-nav {
            border-bottom-color: #78350F; /* border-amber-800 */
            color: #78350F; /* text-amber-800 */
            font-weight: 600;
        }

        /* Efecto de tarjeta al pasar el ratón */
        .card-hover:hover {
            transform: translateY(-4px);
            box-shadow: 0 15px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }

        /* Estilo para asegurar que las imágenes se comporten correctamente */
        .image-container {
            height: 200px; /* Altura fija para la imagen */
            overflow: hidden;
            border-radius: 0.75rem; /* rounded-xl */
        }
    </style>
</head>
<body class="text-gray-800 antialiased">

    <!-- 1. Encabezado -->
    <header class="bg-amber-800 text-white p-6 sm:p-8 shadow-2xl">
        <div class="container mx-auto">
            <h1 class="text-3xl md:text-4xl font-bold">🖼️ Álbum Cultural de Lambayeque</h1>
            <p class="text-lg text-amber-100 mt-1">Un recorrido interactivo por nuestra herencia y orgullo regional.</p>
        </div>
    </header>

    <!-- 2. Navegación Principal (SPA Tabs) -->
    <nav class="sticky top-0 bg-white shadow-md z-10 border-b border-gray-200">
        <div class="container mx-auto flex justify-center space-x-2 sm:space-x-6 p-4 overflow-x-auto whitespace-nowrap">
            <button class="nav-btn text-sm sm:text-base font-medium text-gray-500 hover:text-amber-700 border-b-2 border-transparent px-2 sm:px-4 py-2 transition-all duration-200" data-target="inicio">Inicio</button>
            <button class="nav-btn text-sm sm:text-base font-medium text-gray-500 hover:text-amber-700 border-b-2 border-transparent px-2 sm:px-4 py-2 transition-all duration-200" data-target="patrimonio">Patrimonio</button>
            <button class="nav-btn text-sm sm:text-base font-medium text-gray-500 hover:text-amber-700 border-b-2 border-transparent px-2 sm:px-4 py-2 transition-all duration-200" data-target="gastronomia">Gastronomía</button>
            <button class="nav-btn text-sm sm:text-base font-medium text-gray-500 hover:text-amber-700 border-b-2 border-transparent px-2 sm:px-4 py-2 transition-all duration-200" data-target="danzas">Danzas</button>
            <button class="nav-btn text-sm sm:text-base font-medium text-gray-500 hover:text-amber-700 border-b-2 border-transparent px-2 sm:px-4 py-2 transition-all duration-200" data-target="artesania">Artesanía</button>
        </div>
    </nav>

    <!-- 3. Contenedor de Contenido Principal -->
    <main class="container mx-auto p-4 sm:p-8">

        <!-- Secci'on de Inicio (Visible por defecto) -->
        <section id="inicio" class="content-section">
            <div class="bg-white p-8 rounded-xl shadow-lg border border-gray-200">
                <h2 class="text-3xl font-bold text-amber-700 mb-4">Bienvenido al Corazón de Lambayeque</h2>
                <div class="image-container mb-6">
                    <!-- Imagen de la sección de inicio: Mapa y símbolos de Lambayeque -->
                    <img src="https://placehold.co/1200x600/78350F/FFF?text=Lambayeque+Tierra+Ancestral" alt="Vista panorámica de Lambayeque con símbolos culturales" class="w-full h-full object-cover">
                </div>
                <p class="text-lg leading-relaxed">
                    El departamento de Lambayeque, cuna de culturas milenarias como la Mochica y Sicán, es un epicentro de tradiciones vivas, una gastronomía inigualable y un patrimonio que es orgullo nacional. 
                </p>
                <p class="text-lg leading-relaxed mt-4">
                    Esta aplicación interactiva presenta algunas de sus expresiones más emblemáticas. Use la navegación superior para explorar las diferentes facetas de nuestra rica herencia cultural, desde el oro del Señor de Sipán hasta el sabor del Seco de Cabrito.
                </p>
            </div>
        </section>

        <!-- Sección Patrimonio -->
        <section id="patrimonio" class="content-section hidden">
            <h2 class="text-3xl font-bold text-amber-700 mb-6">🏛️ Patrimonio Arqueológico e Histórico</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">

                <!-- Patrimonio 1: Señor de Sipán -->
                <div class="bg-white rounded-xl shadow-lg border border-amber-200 transition duration-300 card-hover">
                    <div class="image-container">
                        <!-- Imagen: Máscara funeraria del Señor de Sipán -->
                        <img src="https://placehold.co/600x400/92400E/FFF?text=Mascara+Funeraria+Señor+de+Sipán" alt="Réplica de la máscara funeraria del Señor de Sipán" class="w-full h-full object-cover rounded-t-xl">
                    </div>
                    <div class="p-6">
                        <h3 class="text-2xl font-semibold text-amber-900 mb-3">Señor de Sipán y Huaca Rajada</h3>
                        <p class="text-sm text-gray-500 mb-4">Cultura Mochica (Siglos I - IX d.C.)</p>
                        
                        <p class="mt-3">El hallazgo de la tumba intacta del Señor de Sipán revolucionó la arqueología. Este sitio nos conecta directamente con la élite Mochica y su compleja cosmovisión.</p>
                        <p class="mt-2 text-sm text-amber-700 font-medium">Emblema: Oro, plata y joyas de cobre dorado. Ubicación: Zaña.</p>
                    </div>
                </div>

                <!-- Patrimonio 2: Bosque de Pómac -->
                <div class="bg-white rounded-xl shadow-lg border border-amber-200 transition duration-300 card-hover">
                    <div class="image-container">
                        <!-- Imagen: Bosque de Pómac con pirámides -->
                        <img src="https://placehold.co/600x400/CA8A04/FFF?text=Bosque+de+Pómac" alt="Vista panorámica del Santuario Histórico Bosque de Pómac con una pirámide trunca" class="w-full h-full object-cover rounded-t-xl">
                    </div>
                    <div class="p-6">
                        <h3 class="text-2xl font-semibold text-amber-900 mb-3">Santuario Histórico Bosque de Pómac</h3>
                        <p class="text-sm text-gray-500 mb-4">Cultura Sicán (Lambayeque)</p>
                        
                        <p class="mt-3">Hogar de la cultura Sicán, el complejo alberga más de 20 pirámides truncas, rodeadas por un frondoso bosque de algarrobos. Huaca El Oro es famosa por el hallazgo del Tumi.</p>
                        <p class="mt-2 text-sm text-amber-700 font-medium">Emblema: El Tumi de Oro. Ubicación: Ferreñafe.</p>
                    </div>
                </div>

            </div>
        </section>

        <!-- Sección Gastronomía -->
        <section id="gastronomia" class="content-section hidden">
            <h2 class="text-3xl font-bold text-amber-700 mb-6">🍲 Gastronomía (Sabor y Tradición)</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                
                <!-- Gastronomía 1: Seco de Cabrito -->
                <div class="bg-white rounded-xl shadow-lg border border-amber-200 transition duration-300 card-hover">
                    <div class="image-container">
                        <!-- Imagen: Seco de Cabrito -->
                        <img src="https://placehold.co/600x400/B45309/FFF?text=Seco+de+Cabrito" alt="Plato de Seco de Cabrito servido con frejoles y arroz" class="w-full h-full object-cover rounded-t-xl">
                    </div>
                    <div class="p-6">
                        <h3 class="text-2xl font-semibold text-amber-900 mb-3">El Seco de Cabrito</h3>
                        
                        <p class="mt-3">Plato insignia de la región. El cabrito es marinado en chicha de jora, culantro y especias, cocido lentamente y servido con frejoles y arroz.</p>
                        <p class="mt-2 text-sm text-amber-700 font-medium">Ingredientes Clave: Cabrito, chicha de jora y culantro fresco.</p>
                    </div>
                </div>

                <!-- Gastronomía 2: Arroz con Pato -->
                <div class="bg-white rounded-xl shadow-lg border border-amber-200 transition duration-300 card-hover">
                    <div class="image-container">
                        <!-- Imagen: Arroz con Pato -->
                        <img src="https://placehold.co/600x400/10B981/FFF?text=Arroz+con+Pato" alt="Plato de Arroz con Pato de color verde intenso" class="w-full h-full object-cover rounded-t-xl">
                    </div>
                    <div class="p-6">
                        <h3 class="text-2xl font-semibold text-amber-900 mb-3">Arroz con Pato a la Chiclayana</h3>
                        
                        <p class="mt-3">Un plato que exalta el sabor del pato tierno, cocido con arroz, cerveza negra, chicha de jora y culantro, dándole su característico color verde intenso.</p>
                        <p class="mt-2 text-sm text-amber-700 font-medium">Ingredientes Clave: Pato criollo, cerveza negra y ají amarillo.</p>
                    </div>
                </div>
                
            </div>
        </section>

        <!-- Sección Danzas -->
        <section id="danzas" class="content-section hidden">
            <h2 class="text-3xl font-bold text-amber-700 mb-6">🎶 Folclore y Danzas</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">

                <!-- Danza 1: Marinera Norteña -->
                <div class="bg-white rounded-xl shadow-lg border border-amber-200 transition duration-300 card-hover">
                    <div class="image-container">
                        <!-- Imagen: Marinera Norteña -->
                        <img src="https://placehold.co/600x400/F59E0B/FFF?text=Marinera+Norteña" alt="Pareja de bailarines ejecutando la Marinera Norteña con pañuelos" class="w-full h-full object-cover rounded-t-xl">
                    </div>
                    <div class="p-6">
                        <h3 class="text-2xl font-semibold text-amber-900 mb-3">La Marinera Norteña (Lambayecana)</h3>
                        
                        <p class="mt-3">Lambayeque es un escenario principal. Se caracteriza por su elegancia, coquetería y el uso constante del pañuelo como elemento de comunicación entre la pareja.</p>
                        <p class="mt-2 text-sm text-amber-700 font-medium">Rasgo Distintivo: El varón usa sombrero de paja; la dama un vestido de encajes sin zapatos.</p>
                    </div>
                </div>

                <!-- Danza 2: El Huayno y el Tondero -->
                <div class="bg-white rounded-xl shadow-lg border border-amber-200 transition duration-300 card-hover">
                    <div class="image-container">
                        <!-- Imagen: Músicos de Tondero/Huayno -->
                        <img src="https://placehold.co/600x400/991B1B/FFF?text=Músicos+de+Tondero" alt="Músicos tocando guitarra y cajón para un Tondero" class="w-full h-full object-cover rounded-t-xl">
                    </div>
                    <div class="p-6">
                        <h3 class="text-2xl font-semibold text-amber-900 mb-3">El Tondero y el Huayno</h3>
                        
                        <p class="mt-3">Aunque el Tondero es más piurano, Lambayeque lo interpreta con pasión y ritmo propios. El Huayno tiene gran presencia en las zonas andinas de la región.</p>
                        <p class="mt-2 text-sm text-amber-700 font-medium">Instrumentos: Guitarra, cajón y palmas.</p>
                    </div>
                </div>

            </div>
        </section>

        <!-- Sección Artesanía -->
        <section id="artesania" class="content-section hidden">
            <h2 class="text-3xl font-bold text-amber-700 mb-6">👐 Artesanía y Fiestas Populares</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">

                <!-- Artesanía 1: Paja y Barro -->
                <div class="bg-white rounded-xl shadow-lg border border-amber-200 transition duration-300 card-hover">
                    <div class="image-container">
                        <!-- Imagen: Artesanía de Paja -->
                        <img src="https://placehold.co/600x400/D97706/FFF?text=Artesanía+en+Paja" alt="Artesano tejiendo un sombrero de paja de palma" class="w-full h-full object-cover rounded-t-xl">
                    </div>
                    <div class="p-6">
                        <h3 class="text-2xl font-semibold text-amber-900 mb-3">Artesanía en Paja de Palma y Barro</h3>
                        
                        <p class="mt-3">Destacan los sombreros de paja y cestos tejidos a mano, y la cerámica inspirada en motivos Mochica y Sicán que se produce en diversos talleres de la región.</p>
                        <p class="mt-2 text-sm text-amber-700 font-medium">Productos Típicos: Cestería y réplicas arqueológicas.</p>
                    </div>
                </div>

                <!-- Artesanía 2: Festividad del Señor de Sipán -->
                <div class="bg-white rounded-xl shadow-lg border border-amber-200 transition duration-300 card-hover">
                    <div class="image-container">
                        <!-- Imagen: Festividad Señor de Sipán -->
                        <img src="https://placehold.co/600x400/78350F/FFF?text=Festividad+Mochica" alt="Representación de la Ceremonia Mochica o festividad cultural" class="w-full h-full object-cover rounded-t-xl">
                    </div>
                    <div class="p-6">
                        <h3 class="text-2xl font-semibold text-amber-900 mb-3">Festividad del Señor de Sipán</h3>
                        
                        <p class="mt-3">Una celebración reciente que combina el legado histórico con la fe y el folclore moderno. Es una recreación cultural en honor al ancestro milenario.</p>
                        <p class="mt-2 text-sm text-amber-700 font-medium">Eventos Clave: Representaciones teatrales y desfiles.</p>
                    </div>
                </div>

            </div>
        </section>

    </main>

    <!-- 4. JavaScript para la Navegación (SPA Logic) -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const navButtons = document.querySelectorAll('.nav-btn');
            const contentSections = document.querySelectorAll('.content-section');
            let activeSectionId = 'inicio';

            // Función para mostrar la sección activa
            const showSection = (targetId) => {
                contentSections.forEach(section => {
                    section.classList.add('hidden');
                });
                const targetSection = document.getElementById(targetId);
                if (targetSection) {
                    targetSection.classList.remove('hidden');
                }
            };

            // Función para actualizar el estado de los botones de navegación
            const updateNav = (targetId) => {
                navButtons.forEach(btn => {
                    btn.classList.remove('active-nav');
                    if (btn.dataset.target === targetId) {
                        btn.classList.add('active-nav');
                    }
                });
            };

            // Manejador de clics para los botones
            navButtons.forEach(button => {
                button.addEventListener('click', (event) => {
                    const targetId = event.currentTarget.dataset.target;
                    activeSectionId = targetId;
                    showSection(activeSectionId);
                    updateNav(activeSectionId);
                });
            });

            // Inicializar la aplicación: mostrar la sección de inicio y activar el botón
            showSection(activeSectionId);
            updateNav(activeSectionId);
        });
    </script>
</body>
</html>
