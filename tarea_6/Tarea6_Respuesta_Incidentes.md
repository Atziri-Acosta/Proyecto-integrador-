# Tarea 6 · Respuesta a Incidentes Nivel 1

## Acceso no autorizado: flujo L1

**Riesgo → Contención → Escalamiento → Prevención**

👥 **Equipo:**
- Luis García
- Mario Barbosa
- Atziri Acosta
- Ángel García

📊 **Presentación:** [Ver en Canva](https://www.canva.com/design/DAHcJV3uEa0/F8alYDWePMW9zflDQxdtGA/edit)

---

## Parte A. Escenario elegido

**Acceso no autorizado / MFA sospechoso.**

Un usuario reporta que en la madrugada le llegaron varias notificaciones de MFA para aprobar un inicio de sesión que él no hizo.

---

## Parte B. Señales detectadas

- **IP o ubicación geográfica inusual:** inicio de sesión desde otro país.
- **Alertas MFA no solicitadas:** varias notificaciones seguidas.
- **Acceso en horario atípico:** 3:00 a.m., fuera del horario habitual del usuario.

---

## Parte C. Respuesta L1 (paso a paso)

### 1. Contención
- Cerrar todas las sesiones activas de la cuenta de forma remota.
- Restablecer la contraseña y volver a configurar el MFA del usuario.

### 2. Recolección de información
- Capturar la IP, la hora y la ubicación del intento de acceso.
- Guardar capturas de las alertas MFA y los registros de inicio de sesión.

### 3. Escalamiento
- Escalar el incidente al equipo de **Seguridad (SOC)** con la evidencia reunida.

### 4. Documentación
Registrar el ticket con:

| Campo | Detalle |
|---|---|
| Usuario afectado | Nombre y cuenta del usuario |
| Fecha y hora | Hora del intento de acceso |
| Señales detectadas | IP/ubicación inusual, MFA no solicitado, horario atípico |
| Acciones de contención | Sesiones cerradas, contraseña y MFA restablecidos |
| Evidencia | IP, hora, capturas y registros |
| Escalado a | Seguridad (SOC) |

---

## Parte D. Recomendación al usuario

> Rechaza cualquier notificación de MFA que no esperabas y nunca la apruebes. Si recibes una alerta sospechosa, repórtala a soporte de inmediato.

---

*Nota: los datos del escenario (hora, ubicación, IP) son ilustrativos.*
