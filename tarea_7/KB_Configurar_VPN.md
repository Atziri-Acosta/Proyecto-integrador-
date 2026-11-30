# Tarea 7 · Documentación y Base de Conocimiento (KB)

## Guía KB: Configurar VPN Corporativa

**Síntoma → Causa → Solución → Validación → Escalamiento**

👥 **Equipo:**
- Luis García
- Mario Barbosa
- Atziri Acosta
- Ángel García

🎯 **Objetivo:** Documentar un procedimiento claro y reproducible para conectar equipos remotos a la red interna de la empresa.

---

## Parte A. Tema elegido

**Configurar VPN.**

---

## Parte B. Artículo KB

### Título
**Configurar VPN Corporativa en equipos remotos**

### ¿A quién aplica?
Personal remoto e híbrido que trabaja con un equipo corporativo (laptop o PC asignada por la empresa).

### Síntomas
- No hay acceso a la intranet ni a las carpetas compartidas fuera de la oficina.
- Las aplicaciones internas no cargan aunque el equipo sí tiene Internet.
- El cliente VPN muestra el estado **Desconectado** o un error de autenticación.

### Causa probable
- El cliente VPN no está configurado en el equipo.
- El túnel VPN no se autenticó (usuario, contraseña o MFA incorrectos o no aprobados).

### Solución paso a paso
1. Verificar que el equipo tenga conexión a Internet (abrir cualquier página web).
2. Abrir el **cliente VPN corporativo oficial** instalado por TI.
3. Ingresar la puerta de enlace (servidor): **vpn.empresa.com**.
4. Capturar el **usuario y la contraseña institucional**.
5. **Aprobar la notificación de MFA** en el teléfono del usuario.
6. Confirmar que el cliente muestre el estado **Conectado** en pantalla.
7. Verificar la asignación de **IP interna**: abrir CMD y ejecutar `ipconfig`, y revisar que el adaptador VPN tenga una IP de la red interna.

### Validación
- Abrir la **intranet corporativa** y confirmar el acceso a los recursos internos (carpetas compartidas y aplicaciones).
- Opcional: ejecutar `ping` a un servidor interno para confirmar la comunicación.

### Escalamiento (si no funciona)
1. Reiniciar la red local (módem/router o Wi-Fi) y el equipo, y volver a intentar la conexión.
2. Si la falla persiste, **abrir un ticket con TI** y adjuntar:

| Campo | Detalle |
|---|---|
| Usuario afectado | Nombre y cuenta del usuario |
| Fecha y hora | Momento en que ocurrió la falla |
| Mensaje de error | Captura de pantalla del error del cliente VPN |
| Pasos realizados | Pasos de esta guía que ya se probaron |
| Tipo de conexión | Wi-Fi o cable, red de casa o red pública |
| Escalado a | Soporte N2 / Redes |

### Nota de seguridad
> Nunca compartas tus credenciales ni apruebes alertas de MFA que no hayas iniciado tú.

---

*Nota: el servidor `vpn.empresa.com` es ilustrativo; se debe usar la dirección oficial que indique TI.*

---

## Link de la diapositiva

📊 [Ver en Canva](https://www.canva.com/design/DAHcaKf3z6k/5GSmUYvvwuGUSECVT1ctSQ/edit)
