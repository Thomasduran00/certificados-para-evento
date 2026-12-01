# Generador de Certificados

Automatización en Python que lee los datos de participantes desde `participantes.csv`, rellena `plantilla.html` y genera los certificados automáticamente junto con un archivo `index.html`, evitando hacerlos uno por uno a mano.

## ¿Qué problema resuelve?
Hacer certificados de forma manual para cada participante de un evento consume mucho tiempo y es propenso a errores. Este script automatiza la generación de todos los certificados en segundos a partir de los datos del CSV y la plantilla HTML.

## ¿Cómo se usa?
1. Ten Python instalado en tu computador (no requiere instalar librerías externas).
2. Revisa o edita los participantes en `participantes.csv` y el diseño en `plantilla.html`.
3. Abre una terminal en la carpeta donde está `generar_certificados.py` y ejecuta:
   python generar_certificados.py
   (Si `python` no funciona, usa `py generar_certificados.py`.)
4. Abre `index.html` o cualquier certificado `.html` generado en tu navegador (desde ahí puedes imprimir o guardar en PDF con `Ctrl + P`).

## Vista previa de un certificado
![Ejemplo de certificado](captura_certificado.png)

## Equipo
* Integrante 1 (Líder): Thomas Duran 
* Integrante 2: Brayan Esteven Ninco Culma
* Integrante 3: Juan David Velez Vasquez
