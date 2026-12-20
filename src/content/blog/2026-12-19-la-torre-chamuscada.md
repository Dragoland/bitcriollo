---

title: "🔥 LA TORRE CHAMUSCADA: Un Toma en Llamas, un Cable VGA Fosilizado y la Fuente que Salvó el Día" 
date: 2026-12-19 
tags: \[hardware, fuente, vga, reparacion, electricidad, cuba, servidor\] 
excerpt: "Salí a estirar las piernas y agarrar un poco de vitamina D, y volví con una torre que sobrevivió a un toma corriente en llamas, botones frontales muertos y una fuente de poder haciendo juegos mentales."

---

# 🔥 LA TORRE CHAMUSCADA: Un Toma en Llamas, un Cable VGA Fosilizado y la Fuente que Salvó el Día

## – O cómo un paseo para tomar el sol terminó con un trasplante de energía y un destornillador en los pines de encendido –

---

¡Hola comunidad! 👋 Hoy les traigo una historia que demuestra una verdad universal de nuestro oficio: un técnico nunca está realmente de descanso, ni siquiera cuando sale a la calle con la inocente intención de estirar las piernas y agarrar esa poquita luz solar que alguien como yo logra absorber una vez al mes (cosas de vivir pegado a la pantalla 😅).

Iba yo caminando tranquilo por el barrio cuando una vecina cerca de casa me detuvo. En su cara había ese gesto clásico de *"ojalá me digas que esto tiene arreglo"*. Me contó que su computadora no encendía y, cuando le pregunté qué había pasado, me soltó la bomba: **el tomacorriente donde tenía conectada la PC explotó y cogió fuego** con el equipo conectado. Desde ese incidente, según me explicó, ni la torre ni el monitor daban señales de vida.

Para hacer un trabajo serio y profesional como se merece, decidí cargar tanto con la torre como con el monitor hacia mi "estación de trabajo" (la sala de mi casa) y abrir el expediente con calma.

---

## 📦 EL PRIMER CONTACTO: Un cable VGA al borde de la desintegración

De entrada, empecé por lo más rápido: probar el monitor. Lo conecté y... **¡joya!** Encendió a la primera, sin manchas, sin líneas y funcionando perfectamente.

Eso sí, tengo que hacer una mención especial al **cable VGA** que traía: tenía el plástico tan tostado por el tiempo y el calor que parecía una reliquia arqueológica; literalmente daba miedo tocarlo porque amenazaba con deshacerse en pedazos entre los dedos. Pero bueno, en Cuba la regla de oro es clara: *si funciona y da imagen, no se toca*.

Superado el monitor, tocaba el plato fuerte: la torre. La conecté a la corriente, presioné el botón de encendido y... **nada**. Silencio sepulcral.

---

## 🕸️ LIMPIEZA, TELARAÑAS Y UNA FUENTE CON AMNESIA

Al quitar la tapa lateral del case me encontré con un ecosistema digno de un documental: **había más telaraña que computadora**. Así que antes de sacar conclusiones o hacer pruebas serias, me puse a darle una súper limpieza a fondo para dejarla presentable y descartar cualquier corto por polvo acumulado.

Ya con el interior respirando, empecé a aislar el problema. Fui a buscar la **fuente de poder que había quedado guardada de mi proyecto fallido de servidor casero** (<https://bitcriollo.pages.dev/blog/2026-10-11-servidor-caido>) —esa pobre torre mía sigue donando órganos como una heroína silenciosa— y la conecté. Presioné y... **¡voilà!** La máquina encendió de inmediato.

Pero como un buen técnico siempre desconfía de las victorias fáciles, decidí volver a conectar la fuente original de la vecina para confirmar el fallo. Y aquí es donde la cosa se puso rara: **esta vez sí arrancó, pero sin dar video**. Revisé cables, comprobé conexiones una y otra vez, y nada. Pantalla en negro.

Por un segundo llegué a sospechar que el monitor sí había quedado tocado por el incidente eléctrico. Pero justo cuando estaba dándole vueltas a la cabeza para seguir probando, llegó el invitado infaltable de nuestras vidas: **el apagón**.

No quedó más remedio que tomar un descanso forzoso y esperar a que la corriente regresara al día siguiente (o, siendo totalmente honestos, *cuando decidiera volver*, porque aquí eso no tiene ni horario ni fecha exacta jejeje).

---

## ⚡ EL VEREDICTO: Botones muertos y puenteo al rescate

Cuando por fin volvió la electricidad, regresé a la mesa sin haber movido un solo cable. Intenté encender la PC con su fuente original y otra vez lo mismo: **completamente muerta**.

Y ahí, entre prueba y prueba, me di cuenta de otro daño colateral del cortocircuito en el toma: **la descarga se llevó por delante el panel frontal del case**. Ni el botón de encendido, ni el de reinicio, ni los puertos USB frontales respondían. Para poder trabajar y encender la máquina, tocó tirar del método clásico de la vieja escuela: **hacer puente con un destornillador directamente en los pines de `POWER SW`** en la placa base.

Hice la prueba definitiva:

1. Conecté nuevamente la fuente de repuesto (la del servidor caído) e hice el puente → **Encendió al instante y dio video perfecto.**
2. Volví a poner la fuente original → **Muerte total, ni señal de vida.**

El diagnóstico quedó clarísimo. La explosión del tomacorriente había herido de muerte a la fuente de poder original (dejándola en un estado errático donde a veces intentaba arrancar sin entregar bien las líneas de voltaje) y había frito el panel frontal del case, pero por suerte **el resto de los componentes vitales de la PC sobrevivieron intactos**.

---

## 🏁 CASO RESUELTO (Y UNA PENDIENTE PARA LA ELECTRÓNICA)

Para cerrar el trabajo con garantías, la solución fue directa y segura: dejar la computadora operando con una **fuente "nueva"** (nueva para los dueños, cortesía de mi banco de piezas) y explicarle a la vecina el detalle de los botones frontales para que puedan encenderla sin problemas mientras tanto.

La fuente original dañada me la quedé apartada; más adelante, cuando tenga la oportunidad, me gustaría llevársela a algún técnico electrónico para diagnosticar exactamente qué se quemó adentro (probablemente capacitores inflados, algún varistor reventado o la fuente de *standby*). Ya veremos en qué queda esa autopsia.

Al final, la PC se fue para su casa completamente funcional, con video impecable y una vecina sumamente agradecida. Otro caso más resuelto y otra batalla ganada a los picos de voltaje y a las telarañas.

---

## 💻 LO QUE APRENDÍ EN ESTA AVENTURA

* **Nunca confíes en una fuente que "a veces" arranca:** Que una fuente logre girar los ventiladores no significa que esté sana. Si después de un pico de corriente o un corto no entrega video o muere de forma intermitente, lo más seguro es descartarla antes de que dañe la placa base.
* **Un buen banco de repuestos te ahorra horas:** Una vez más, las piezas del servidor caído volvieron a salvar el día. Tener una fuente de prueba a mano convierte un diagnóstico eterno en una cuestión de minutos.
* **La protección eléctrica no es un lujo:** Cuando un toma explota, lo primero que suele sacrificarse es la fuente (y a veces el panel frontal), protegiendo el resto del equipo. Invertir en una regleta con supresor de picos o un protector de voltaje siempre sale más barato que lamentarlo después.

---

## ¿Y ustedes? ¿Han tenido que rescatar equipos después de explosiones de tomas o picos eléctricos brutales? ¿Alguna vez han tenido que encender su PC puenteando los pines por meses?

**¡Los leo!** 👇 Dejen sus anécdotas de guerra abajo en los comentarios.

---

\~ Dragoland 🐉\
*Técnico empírico, cazador de telarañas y rescatista oficial de PCs del barrio*

---

## 📲 ¿Te gustan estas crónicas técnicas?

Visita mi sitio web para más contenido, software y guías prácticas:\
👉 **https://bitcriollo.pages.dev**

Y si quieres estar al día con mis publicaciones y debates, únete a mi canal de Telegram:\
👉 **https://t.me/diario_del_informatico**

#Hardware #FuenteDePoder #ReparacionPC #Electricidad #Cortocircuito #VGA #BitCriollo #Cuba #Tecnologia
