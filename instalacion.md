Guía de Instalación: SuperCollider y Herramientas Base
Esta guía asegura que el entorno de trabajo esté listo para los talleres de Live Coding, Instrumentos Híbridos y Sonificación.



1. Descarga de SuperCollider (Versión 3.13+)


🐧 Ubuntu / Linux (Recomendado)
Como usuario de Ubuntu, tienes la ventaja de la estabilidad en tiempo real.

Abre la terminal y añade el repositorio oficial:

Bash
sudo add-apt-repository ppa:supercollider/ppa
sudo apt update
sudo apt install supercollider supercollider-plugins-common
Importante: Para evitar problemas de latencia, instala jackd2 y configura los límites de tiempo real:

Bash
sudo apt install jackd2


🪟 Windows
Descarga el instalador .exe desde supercollider.github.io.

Crítico: Instala ASIO4ALL (asio4all.org) para reducir el retraso del audio (latencia). Sin esto, el Live Coding es casi imposible en Windows.


🍎 MacOS
Descarga el archivo .dmg desde el sitio oficial.

Arrastra SuperCollider a tu carpeta de Aplicaciones.

Si el sistema bloquea la apertura, ve a Ajustes del Sistema > Privacidad y Seguridad y selecciona "Abrir de todos modos".




2. Instalación de Extensiones (Quarks)
Utilizaremos librerías adicionales para facilitar el manejo de datos y síntesis. Ejecuta estas líneas dentro de SuperCollider (una por una, presionando Ctrl+Enter o Cmd+Enter):

Supercollider
// Instala la gestión de paquetes
Quarks.install("API"); 
Quarks.install("SuperDirt"); // Opcional, para usuarios de TidalCycles
Quarks.install("Arduino");   // Vital para el curso de Instrumentos Híbridos
4. Verificación del Sistema
Una vez instalado, ejecuta este código para probar que el audio funcionan

Supercollider
s.boot
{ SinOsc.ar(440, 0, 0.2) }.play;

Notas para el Alumno
Hardware: Traer audífonos (preferentemente de cable) para evitar latencia de Bluetooth.

Soporte: Si tienes problemas con los drivers de audio en Windows o el servidor Jack en Linux, consulta la sección de Issues de este repositorio.

Instrucciones para que tú lo subas a GitHub:
Guarda este texto como instalacion.md en tu carpeta local.

En la terminal ejecuta:

Bash
git add instalacion.md
git commit -m "Agregada guía de instalación multiplataforma"
git push origin main