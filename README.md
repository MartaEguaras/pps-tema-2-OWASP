# ACTIVIDADE OWASP

## INDICE

1. [Introducción.](#1-introducción)
2. [Análisis vulnerabilidad](#2-análisis-vulnerabilidad)
3. [Situaciones afectadas por la vulnerabilidad](#3-situaciones-afectadas-por-la-vulnerabilidad)
4. [Video: explicación.](#4-video-explicación)

---

## 1. Introducción.

En este trabajo analizo la vulnerabilidad **A01:2025 – Broken Access Control** (control de acceso roto), que ocupa el primer puesto dentro del **OWASP Top 10:2025** para aplicaciones web.

El control de acceso es lo que decide qué puede hacer o ver cada usuario dentro de una aplicación después de identificarse. Cuando falla, una persona puede acceder a páginas, datos o funciones que no le corresponden, ya sea de otros usuarios o de administración. He elegido esta vulnerabilidad porque es muy habitual en webs y APIs, se entiende bien con ejemplos cotidianos y permite ver de forma clara qué pasa cuando falta una comprobación básica en el servidor.

---

## 2. Análisis vulnerabilidad

El control de acceso roto ocurre cuando una aplicación no comprueba bien en el servidor si el usuario que hace una petición tiene permiso para ese recurso o esa acción. A veces la web oculta un botón o un enlace pensando que así ya está protegido, pero la ruta o el parámetro siguen respondiendo si alguien los pide directamente.

### 1. Cómo funciona y por qué pasa

* **Denegar por defecto (*deny by default*):** si no hay una regla que permita expresamente el acceso, el sistema debe bloquearlo. Si se deja abierto por descuido, cualquiera puede colarse.
* **Permisos por rol:** distinguir lo que puede hacer un usuario normal de lo que puede hacer un administrador o moderador, comprobándolo siempre en el servidor y no solo escondiendo menús en la pantalla.
* **Propiedad del recurso (*ownership*):** comprobar que el dato que se pide (una factura, un perfil, un mensaje) pertenece realmente al usuario que ha iniciado sesión.

### 2. Consecuencias y mitigación

Si falla el control de acceso, un usuario puede ver o borrar datos de otras personas, cambiar ajustes del sistema o entrar a zonas de administración. Para evitarlo, hay que validar en el servidor la sesión, el rol y la propiedad del recurso en cada petición, aplicar denegación por defecto y registrar los intentos de acceso no autorizados.

---

## 3. Situaciones afectadas por la vulnerabilidad

### 1. Entrar a una zona de administración probando rutas en el navegador (*Forceful Browsing*)

* **Escenario:** Una aplicación web no muestra el enlace al panel de administración a los usuarios normales, dando por hecho que nadie sabrá cuál es la dirección si no aparece en el menú.
* **Cómo se manifiesta la vulnerabilidad:** Al probar distintas rutas de administración directamente en la barra de direcciones del navegador (como `/admin`, `/administrator` u otras variantes), el servidor carga el panel y deja hacer acciones de administrador sin comprobar si el usuario tiene permiso para estar ahí.
* **Mitigación aplicable:** Aplicar denegar por defecto y comprobar siempre en el servidor que el usuario ha iniciado sesión y tiene rol de administrador antes de mostrar la página o ejecutar cualquier acción.

### 2. Ver datos o documentos de otra persona cambiando el ID en la URL (*IDOR*)

* **Escenario:** Una página muestra el perfil, una nota o una factura usando un identificador visible en la dirección, por ejemplo `https://ejemplo.com/factura?id=10`.
* **Cómo se manifiesta la vulnerabilidad:** La web comprueba que estás conectado, pero no mira si el `id=10` es tuyo. Si cambias el `10` por el `11` en la URL, el servidor te enseña la información que pertenece a otra cuenta.
* **Mitigación aplicable:** Comprobar en el servidor que el recurso pedido pertenece al usuario de la sesión activa (por ejemplo, filtrando en la consulta por el usuario autenticado) y denegar el acceso si no coincide.

### 3. Escalada vertical manipulando parámetros en el navegador

* **Escenario:** Una web controla los permisos de cada cuenta usando datos que envía el propio navegador del usuario, como un campo oculto en un formulario, una *cookie* sin proteger o un parámetro en la petición (por ejemplo, `usuario=marta&rol=usuario`).
* **Cómo se manifiesta la vulnerabilidad:** Un usuario normal cambia ese valor antes de enviarlo (por ejemplo, pasando `rol=usuario` a `rol=admin`). Como el servidor da por bueno lo que llega desde el navegador sin comprobarlo en su base de datos, el usuario sube de nivel (escalada vertical) y consigue permisos de administrador sin tener derecho a ellos.
* **Mitigación aplicable:** No fiarse nunca de los permisos o roles que llegan desde el navegador del usuario. El servidor debe comprobar siempre en su propia base de datos o sesión segura qué rol real tiene la cuenta antes de dejarle hacer ninguna acción, y denegar el acceso por defecto si no es administrador.

---

## 4. Video: explicación.

Como ya había trabajado antes con **PortSwigger Web Security Academy** y me resulta cómodo por la claridad con la que están planteados sus laboratorios, he decidido usar uno de sus escenarios de control de acceso para hacer la demostración práctica en vídeo en un entorno aislado desde el navegador.

Este vídeo se basa en la primera situación del apartado anterior (**Entrar a una zona de administración probando rutas en el navegador**): muestro cómo se llega a una ruta de administración probando direcciones en el navegador sin tener privilegios de administrador y qué ocurre al no comprobar el rol en el servidor.

No basta con ocultar el enlace del panel en el menú de la web, porque cualquiera puede escribir la dirección a mano. Para evitarlo hay que configurar el servidor con la regla de denegar por defecto, de forma que cualquier página o acción privada esté bloqueada si no tiene un permiso explícito.

Además, cada vez que alguien intente entrar a la ruta de administración o pulsar cualquiera de sus opciones (como borrar un usuario), el propio servidor debe comprobar dos cosas antes de responder: primero, que esa persona tiene una sesión válida iniciada; y segundo, que su cuenta tiene asignado el rol de administrador en la base de datos. Si no cumple ambas condiciones, el servidor debe cortar el acceso y devolver un error de prohibido. 

Video: https://github.com/MartaEguaras/actividade-owasp-02/blob/main/Grabaci%C3%B3n%20de%20pantalla%202026-12-08%20115934.mp4
