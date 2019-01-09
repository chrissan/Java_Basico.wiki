


# Cómo instalar Java SE Development Kit 8 Downloads en Windows
## Descarga
* Nos dirigimos a la siguiente página -> [JDK 1.8.0_192](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Aceptamos el acuerdo de licencia y descargamos el archivo remarcado en la siguiente imagen:
![as](https://drive.google.com/uc?authuser=0&id=1U1dhY0XqygaOaLuZqlLlOEVW5dfLfYQF)
## Instalación
Una vez descargado procede a ejecutar el archivo con nombre **jdk-8u192-windows-x64.exe**
* Daremos siguiente, siguiente recordando la dirección donde elijamos instalar Java:


![ab](https://drive.google.com/uc?authuser=0&id=1oM538ebLME3DL4Mh9yhOUWKdhB0LtnBc)
* Al final obtendremos un mensaje de instalación exitosa
## Establecer variables de entorno
* Para establecer nuestras variables de entorno, basta con dirigirnos a la siguiente ruta:
Panel de Control -> Sistema y Seguridad -> Sistema -> Configuración avanzada del sistema.

* Dentro de la pantalla de opciones veremos la que dice **Variables de entorno**, la seleccionamos.
![am](https://drive.google.com/uc?authuser=0&id=1Rv0qduyY65AEfMsIZGAxf6Keejofxrpb)

* Ahora dentro de las __variables de usuario__ veremos una que se llama _Path_ la seleccionamos y en seguida elegimos la opción de editar.
![am](https://drive.google.com/uc?authuser=0&id=1swNgBJyBy1jGl3Ov9l0528KraKQFyXP5)


* Tendremos una nueva venta que tiene por nombre __Editar variable de entorno__, seleccionamos __Nuevo__ y ahora ingresamos la dirección de la carpeta __bin__ de la dirección donde instalamos Java __(En mi caso es C:\Program Files\Java\jdk1.8.0_192\bin)__ _Paso 1 de Instalación_.
![am](https://drive.google.com/uc?authuser=0&id=1GmJrTP30RwEAgpLDrCxRCplUqCvpzhMr)



* Damos en **Aceptar** en todas las ventas y abrimos la linea de comandos de windows "_CMD_" ejecutamos el siguiente comando:       
`java -version`.

![am](https://drive.google.com/uc?authuser=0&id=1EU9J8UL-906c6K_e6v6l5xa8Y6mzpx8h)

# 🥇 Felicidades, ya tienes configurado Java en Windows!! 