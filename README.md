# ClubDepCue: abonados, entradas y control de acceso para un club de fútbol

Sistema completo para gestionar los abonados y el acceso al estadio de un club de fútbol profesional en Ecuador: venta de abonos, mapa de asientos, códigos QR dinámicos, validación en puerta y una aplicación para los socios.

Proyecto freelance desarrollado para el Club Deportivo Cuenca.

> **El código es privado.** Este repositorio muestra qué hace el sistema, cómo está construido y algunas pantallas. Puedo enseñar el código en un proceso de selección.

## Qué resuelve

El sistema une en una sola plataforma todo el ciclo del abonado:

1. El club configura temporadas, partidos, localidades, zonas, asientos y tarifas.
2. El socio compra su abono desde la app o en taquilla, y recibe un **QR personal**.
3. En cada puerta, el personal escanea el QR con la app de control y el sistema valida al instante si puede entrar a esa localidad en ese partido.
4. La administración ve la ocupación, los ingresos y la asistencia en tiempo real.

## Arquitectura

```mermaid
flowchart TB
    socios["📱 App de socios<br/>Flutter"]
    puerta["📷 App de puerta<br/>Flutter · escáner QR"]
    web["🖥️ Panel administrativo<br/>Angular 21 · PrimeNG"]

    subgraph api["API REST · Java 21 · Spring Boot 4"]
        seg["Spring Security · JWT<br/>permisos por módulo y localidad"]
        subgraph dominio["Dominio"]
            direction LR
            abonos["Abonos, membresías<br/>y reservas"]
            estadio["Estadio<br/>localidad → zona → asiento"]
            acceso["Control de acceso<br/>QR firmado con HMAC"]
            pagos["Pagos"]
            avisos["Notificaciones"]
        end
        tareas["Tareas programadas · Quartz<br/>reservas vencidas, cuotas, avisos"]
        seg --> dominio
        tareas --> dominio
    end

    socios -- HTTPS --> seg
    puerta -- HTTPS --> seg
    web -- HTTPS --> seg
    dominio --> db[("PostgreSQL<br/>scripts versionados")]
    pagos --> payphone["PayPhone"]
    avisos --> fcm["Firebase Cloud Messaging"]
    seg -. "recuperar contraseña" .-> mail["Correo SMTP"]
```

### Validación en puerta

El QR del socio cambia cada minuto: lleva el abono, la franja de tiempo y una firma HMAC-SHA256. La API acepta la franja actual y la anterior o siguiente, y bloquea la fila del abono para que dos puertas no dejen pasar el mismo código a la vez.

```mermaid
sequenceDiagram
    autonumber
    participant S as App de socios
    participant P as App de puerta
    participant A as API
    participant D as PostgreSQL

    S->>A: Pide su QR del día
    A-->>S: "A:abono:franja.firma" (caduca en ≤ 60 s)
    P->>A: Escanea el código y el partido en curso
    A->>A: Verifica la firma y la franja (±1 min)
    alt Firma inválida o código caducado
        A->>D: Registra el intento rechazado
        A-->>P: QR inválido / QR expirado
    else Firma válida
        A->>D: Comprueba membresía activa, asiento,<br/>temporada, transferencias y localidad del guardia
        A->>D: SELECT … FOR UPDATE del abono
        alt Ya entró a este partido
            A-->>P: Abonado ya ingresado
        else Primer ingreso
            A->>D: Registra el ingreso
            A-->>P: ✅ Acceso permitido: asiento y localidad
        end
    end
```

### Cobro con PayPhone

```mermaid
sequenceDiagram
    autonumber
    participant S as App de socios
    participant A as API
    participant PP as PayPhone

    S->>A: Reserva asientos (importe congelado)
    S->>A: Inicia el pago
    A-->>S: Referencia única y enlace de pago<br/>(repetir la llamada devuelve la misma referencia)
    S->>PP: Paga en la caja de PayPhone
    PP->>A: Vuelve con el id de la transacción
    A->>PP: Consulta el resultado
    A->>A: ¿Aprobada, misma referencia,<br/>mismo importe en USD?
    alt Todo coincide
        A-->>S: Abono emitido con su QR
    else No coincide
        A-->>S: Pago no confirmado
    end
```

| Componente | Tecnología | Función |
|---|---|---|
| API REST | Java 21, Spring Boot 4, Spring Security con JWT, Spring Data JPA, Quartz, PostgreSQL, Docker | Abonados, temporadas, partidos, asientos, ventas, QR, accesos, reportes y notificaciones |
| Panel administrativo | Angular 21 (standalone, signals), PrimeNG 21, TypeScript, pruebas con Playwright | Gestión diaria del club |
| App de puerta | Flutter, escáner QR, almacenamiento seguro | Validación de ingresos por localidad |
| App de socios | Flutter, Firebase Cloud Messaging | Compra de abonos, QR personal y avisos |

## Decisiones técnicas destacadas

- **QR dinámico firmado con HMAC:** el código no se puede falsificar ni reutilizar en otra localidad o partido; el secreto se comparte entre réplicas.
- **Seguridad por roles y permisos granulares:** JWT, permisos por módulo y ajustes por usuario; las cuentas de puerta solo pueden escanear y ver el partido en curso.
- **Modelo de estadio jerárquico:** localidad → sublocalidad → zona → asiento, con tarifas configurables en cualquier nivel y un mapa visual de ocupación.
- **Pagos verificados en servidor:** con PayPhone, la API congela el importe al reservar, genera la referencia y confirma estado, moneda, importe y referencia contra la pasarela antes de emitir el abono.
- **Trazabilidad comercial:** una membresía con historial financiero no se borra; se cancela para conservar la auditoría.
- **Migración a Angular 21** del panel completo, con sistema de diseño propio sobre PrimeNG y temas intercambiables.
- **Producción sin sorpresas:** el esquema de base de datos no se modifica al arrancar; los cambios se aplican con scripts versionados.

## Pantallas

Capturas del panel administrativo en el entorno de desarrollo. Los datos personales están difuminados.

| | |
|---|---|
| ![Panel principal](capturas/01-panel-principal.png) **Panel principal:** abonados, suscripciones, ocupación y mapa del estadio | ![Mapa de asientos](capturas/02-mapa-de-asientos.png) **Mapa de asientos:** ocupación por zona, asiento a asiento |
| ![Localidades](capturas/03-localidades.png) **Localidades y secciones:** capacidad, abonos y disponibilidad | ![Membresías](capturas/04-membresias.png) **Membresías:** vigencia, asientos y estado de cada abono |
| ![Validador QR](capturas/07-validador-qr.png) **Validador de acceso:** escaneo o carga de la imagen del QR | ![Usuarios y permisos](capturas/09-usuarios-y-permisos.png) **Usuarios y permisos:** roles y localidades por usuario |
| ![Registro de abonado](capturas/06-registro-de-abonado.png) **Registro de abonados** | ![Partidos](capturas/08-partidos.png) **Programación de partidos** por temporada |

## Mi papel

Diseño y desarrollo de punta a punta: arquitectura, API, panel web, las dos apps móviles y despliegue.

## Contacto

[LinkedIn](https://www.linkedin.com/in/christian-quinde-t-87767147) · [Portafolio](https://ingdevcq.github.io/portfolio/)
