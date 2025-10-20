PRUEBAS DE API – FAKESTOREAPI (LOGIN ENDPOINT)
----------------------------------------------
Framework utilizado: JMeter 5.6.3


REQUISITOS PREVIOS:
-------------------
1. Tener instalado:
   - Java JDK 11 o superior.
   - Apache JMeter 5.6.3 (GUI y configurado en la variables de entorno de la máquina).
   - Opcional: Un editor o IDE para visualizar scripts JMX (por ejemplo: VS Code, Notepad++).

2. Clonar este proyecto en tu máquina local usando la siguiente URL: https://github.com/tuusuario/GSI-retoJMeter.git.


INSTRUCCIONES DE EJECUCIÓN:
---------------------------
1. Abrir una terminal o consola en la raíz del proyecto.

2. Ejecutar JMeter en modo GUI o línea de comandos para correr el script de pruebas:

   Modo GUI:
   - Abrir 'login_test.jmx' en JMeter.
   - Ejecutar la prueba usando el botón "Start".

   Modo línea de comandos:
   jmeter -n -t login_test.jmx -l resultados.jtl -e -o ./ReporteHTML

3. Una vez finalizada la ejecución, los resultados se generan automáticamente:
   - Archivo de resultados JTL: 'resultados.jtl'
   - Reporte HTML de JMeter: carpeta 'ReporteHTML/index.html'

4. Abrir 'ReporteHTML/index.html' en un navegador para visualizar métricas como:
   - Throughput
   - Tiempos de respuesta
   - Errores
   - Gráficos y percentiles


ESTRUCTURA DEL PROYECTO:
------------------------
GSI-retoJMeter/
|
|- login_test.jmx           : Script de prueba de carga configurado para el endpoint de login.
|- ReporteHTML/             : Reportes HTML generados automáticamente por JMeter.
|- README.txt               : Instrucciones de ejecución y estructura del proyecto.


OBSERVACIÓN:
------------
- El reporte HTML en 'ReporteHTML/index.html' muestra los resultados de la ejecución, incluyendo métricas clave como:
   - Total de solicitudes: 120
   - Tiempo promedio de respuesta: 327 ms
   - Tiempo mínimo/máximo de respuesta: 286 ms / 1487 ms
   - Throughput: 5.11 solicitudes/s
   - Tasa de errores: 0%

- Estos resultados permiten validar la estabilidad y rendimiento del endpoint de login bajo carga sostenida y sirven como referencia para futuras pruebas de escalabilidad.
