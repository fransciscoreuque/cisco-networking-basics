# Cisco Networking Basics - Mi Portafolio de Redes

¡Bienvenido/a a mi repositorio de aprendizaje! En este espacio documento de forma práctica y visual los conceptos fundamentales de redes adquiridos durante mi formación en Cisco Networking Academy, utilizando herramientas esenciales de la industria como **Cisco Packet Tracer** y **Wireshark** sobre un entorno Linux (Linux Mint).

El objetivo de este repositorio es consolidar el conocimiento teórico (Capa 2, direccionamiento MAC, medios físicos) mediante la experimentación real y el análisis de tráfico.

---

## 🔬 Laboratorio 1: Comportamiento del Switch y Flooding (Capa 2)

### 📌 Introducción Teórica
Un switch de Capa 2 opera en la capa de Enlace de Datos y es responsable de dirigir el tráfico dentro de una red local (LAN) utilizando direcciones físicas (MAC). Cuando un switch se enciende, su tabla de direcciones MAC (*MAC Address Table*) está completamente vacía. 

Si un dispositivo envía una trama hacia un destino que el switch aún no conoce (Unicast Desconocido), el switch implementa un mecanismo llamado **Inundación (Flooding)**: clona la trama y la reenvía por absolutamente todos sus puertos activos, excepto por el puerto por el cual ingresó la trama, garantizando así que el mensaje llegue a su destino y permitiendo al switch aprender nuevas direcciones en el proceso.

---

### Desarrollo del Laboratorio



![Network schema.](img/schema.png "network schema.")

#### 1. Topología Inicial
Diseñé una red con dos switches interconectados (`Switch0` y `Switch1`) y cuatro terminales (PCs y Laptops) configuradas en la misma subred (`192.168.1.0/24`). Pese a estar conectadas a los switchs con motivos meramentes academicos no le asigne ip a los demas terminales que no interfieren en la comunicacion para demostrar que sin una adecuada configuracion los dispositivos no funcionan correctamente

*Antes de generar tráfico, verifiqué el contenido de la tabla de reenvío del switch, la cual esta compuesta por el unico dispositivo correctamente configurado:*

```bash
Switch0# show mac-address-table
```
![mac address table](img/1.png "response")

#### 2. Demostración del Flooding (Modo Simulación)
Al ejecutar un comando ping desde la PC0 hacia la PC destino del otro extremo, se observa gráficamente cómo el Switch0 multiplica el sobre digital hacia todos los caminos posibles debido al desconocimiento de la dirección de destino.

![flooding mac address](img/flooading.gif "response")


