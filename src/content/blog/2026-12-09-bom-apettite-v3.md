---
title: "🍽️ BOMAPETTITE v3.0: Un Sistema de Pedidos por QR 100% Offline hecho a Medida en Python"
date: 2026-12-09
tags: \[python, fastapi, pyside6, sqlite, qr, software, opensource, negocios, cuba\]
excerpt: "Después de fusionar lo mejor de dos versiones anteriores, nace BomApettite v3.0: un sistema completo de gestión de pedidos por QR para restaurantes y cafeterías que funciona sin internet, con impresión térmica ESC/POS y panel de escritorio nativo."
---

# 🍽️ BOMAPETTITE v3.0: Un Sistema de Pedidos por QR 100% Offline hecho a Medida en Python

## – O cómo digitalizar un restaurante o cafetería en red local sin depender de la nube ni de suscripciones eternas –

¡Hola comunidad! 👋 Hoy vuelvo a hacer una pausa en las placas base quemadas, los discos moribundos y las cirugías de smartphones para presentarles el que probablemente sea el proyecto de software más ambicioso, sólido y completo que he desarrollado hasta la fecha: **BomApettite v3.0**.

Si vives en Cuba (o en cualquier lugar donde el internet móvil sea caro, intermitente o directamente inexistente dentro de un local cerrado), sabes que depender de plataformas en la nube para gestionar un negocio gastronómico es un acto de fe. Si se cae la red, se paraliza la cocina. Si el servidor externo falla, nadie puede pedir.

Con esa premisa nació **BomApettite**: un sistema integral de gestión de pedidos mediante **códigos QR** diseñado para funcionar **100% offline**, corriendo íntegramente sobre el router WiFi local del establecimiento. El cliente llega, escanea el QR de su mesa con su propio teléfono (sin instalar ninguna aplicación ni registrarse), elige lo que quiere comer y el pedido salta al instante en la pantalla de caja y cocina.

Esta **versión 3.0** es la primera edición estable y lista para el público general, resultado de fusionar la experiencia de usuario fluida de mi primera versión (búsqueda instantánea, carrito desplegable, animaciones) con la arquitectura limpia, modular y blindada de la segunda iteración.

🔗 **Código fuente abierto (Licencia MIT):** [github.com/Dragoland/bom-apettite](https://github.com/Dragoland/bom-apettite)
🛒 **Versión empaquetada y lista para tu negocio:** [bitcriollo.pages.dev/tienda/bom-apettite-software](https://bitcriollo.pages.dev/tienda/bom-apettite-software)

---

## 💻 LA ARQUITECTURA: Un ecosistema autocontenido en una sola carpeta

No quería un monstruo pesado que exigiera configurar Docker, Nginx, Redis y tres servidores distintos para poder vender una taza de café. Quería algo que cualquier PC con Windows, Linux o macOS pudiera levantar con un solo clic, pero con ingeniería seria por debajo:

* **Backend Embebido (`FastAPI` + `Uvicorn`)**: Corre dentro de un hilo dedicado (`QThread`) de la propia aplicación de escritorio, con apagado limpio (*graceful shutdown*) para no corromper datos al cerrar.
* **Base de Datos (`SQLAlchemy 2.0` + `SQLite`)**: Cero configuración externa. Toda la operación —productos, mesas, pedidos, tickets e imágenes— vive en una única carpeta fácil de respaldar en un pendrive.
* **Panel de Escritorio Nativo (`PySide6` / Qt 6)**: Una interfaz rápida y oscura (con nuestro clásico acento Azul Arch 😎) pensada para soportar jornadas completas en barra o caja.
* **Carta Móvil (`HTML5` + `CSS3` + `JS Vanilla`)**: Ligera, responsiva, protegida contra ataques XSS y con actualización de configuración en caliente (`Cache-Control: no-store`).

---

## 🚀 ¿QUÉ PUEDE HACER BOMAPETTITE v3.0?

El flujo está pensado de punta a punta para resolver los problemas reales del día a día en un restaurante, cafetería, bar o *food truck*:

1. **Carta Digital Interactiva y Modo "Para Llevar":** Los clientes filtran por categorías, buscan platos al instante, añaden notas para cocina (*"sin cebolla"*, *"término medio"*) y siguen el estado de su orden en vivo desde su móvil (*Pendiente → Preparando → Listo → Entregado*). Además, incluye una mesa virtual **Para llevar (`?rapido=1`)** ideal para mostradores y recogida rápida.
2. **Monitor de Pedidos en Tiempo Real:** Cada vez que entra una orden desde una mesa, el panel emite una alerta sonora (con respaldo automático al *beep* del sistema si falla el audio) y lanza una notificación de escritorio.
3. **Gestión Inteligente de Mesas y QR:** Creas una mesa y el sistema genera automáticamente un PNG listo para imprimir con el código QR, el nombre de la mesa y la URL debajo. Si renuevas o cambias el nombre de la mesa, el QR se regenera solo.
4. **Impresión Térmica Profesional (`ESC/POS` + `CUPS`):** Compatible con impresoras térmicas de 58mm y 80mm tanto por red (puerto 9100) como por USB, con autodetección de dispositivos y respaldo automático a archivos `.txt` en caso de que se acabe el papel o falle la impresora.
5. **Dashboard y Reportes Financieros:** Gráficos nativos (`Qt Charts`) de ventas por hora y por categoría, cálculo de ticket promedio, producto estrella y exportación de cierres de caja en **Excel (multi-hoja)**, **CSV** y **JSON**.

---

## 🛠️ DOS FORMAS DE OBTENERLO: Código Abierto o Llave en Mano

Como firme defensor del software libre, **el código fuente de BomApettite es y seguirá siendo abierto bajo licencia MIT** en GitHub. Si eres desarrollador, técnico o simplemente te gusta cacharrear con Python, puedes clonarlo, auditarlo, levantar el entorno virtual y correrlo tú mismo:

```bash
git clone https://github.com/Dragoland/bom-apettite.git
cd bom-apettite
python -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate
pip install -e .
python main.py
```

*(Nota para usuarios de Linux: recuerda tener instaladas las librerías gráficas base de XCB/EGL que pide PySide6; en el `README` del repo dejé el comando exacto).*

Ahora bien, **si tienes un negocio gastronómico y no quieres pelearte con terminales, entornos virtuales ni dependencias**, también he preparado una edición comercial lista para producción:

👉 **Adquiere la versión preparada aquí:** [https://bitcriollo.pages.dev/tienda/bom-apettite-software](https://bitcriollo.pages.dev/tienda/bom-apettite-software)

Esta modalidad incluye el software compilado y empaquetado a medida según las necesidades de tu local, configuración inicial de identidad/assets, soporte técnico directo y actualizaciones garantizadas.

---

## 🔥 MI REFLEXIÓN PERSONAL: Del taller de hardware a resolver problemas reales

Desarrollar BomApettite v3.0 fue un ejercicio brutal de disciplina. Tuve que lidiar con detalles que no se ven a simple vista: evitar compromisos parciales en la base de datos si un plato se agota justo cuando un cliente pulsa "Pedir", sanear entradas contra XSS en la carta web, asegurar escrituras atómicas en la configuración y pulir el manejo de sesiones en SQLAlchemy para que la interfaz nunca se congele.

Ver cómo unas líneas de Python pueden transformar un viejo PC de oficina y un router WiFi común en el cerebro operativo de un restaurante me confirma que la buena ingeniería no consiste en usar la tecnología más cara o de moda, sino en construir herramientas resilientes que funcionen cuando más se necesitan.

---

## ¿Y ustedes? ¿Qué opinan de digitalizar negocios locales con soluciones 100% offline? ¿Se animan a probar el repositorio o conocen algún local al que le vendría de maravilla?

**¡Los leo!** 👇 Como siempre, las estrellas en GitHub, los reportes de errores y sus comentarios son el mejor combustible para seguir creando.

\~ Dragoland 🐉

*Estudiante de Ingeniería en Ciencias Informáticas (UCI), desarrollador empírico y apasionado del software libre*

---

## 📲 ¿Te gustan estos proyectos y crónicas técnicas?

Visita mi sitio web para conocer mis servicios, software y guías prácticas:

👉 **https://bitcriollo.pages.dev**

Y si quieres estar al día con mis lanzamientos y debates técnicos, únete a mi canal de Telegram:

👉 **https://t.me/diario_del_informatico**

#Python #FastAPI #PySide6 #BomApettite #OpenSource #SoftwareLibre #Restaurantes #CodigoQR #BitCriollo #Cuba #Desarrollo
