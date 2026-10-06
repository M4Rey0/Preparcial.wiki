# UniConecta — Wiki

Wiki del proyecto real contenido en `uni-conecta-arreglado.zip`.

UniConecta es un frontend académico en **Next.js + React + TypeScript** para conectar estudiantes mediante perfiles, descubrimiento, compatibilidad, conexiones, chat, grupos, eventos y moderación.

## Alcance real

- Persistencia: `localStorage`.
- Idiomas: español e inglés.
- Compatibilidad: simulación local por reglas; no consume una API de IA.
- Chat: conversación compartida entre cuentas del mismo navegador/origen.
- Pruebas: 60 casos `UT-...` + 49 casos de regresión = **109 casos**.
- Docker: `Dockerfile` y `compose.yaml` incluidos.


---

# Introducción

**UniConecta** es un prototipo académico que permite registrar cuentas, administrar perfiles, descubrir estudiantes, analizar compatibilidad, gestionar conexiones, conversar, crear grupos de estudio, publicar eventos y usar herramientas de moderación.

El proyecto usa **Next.js App Router, React y TypeScript**. No tiene backend ni base de datos remota: los datos se conservan en `localStorage` del navegador.

Las HU se identifican en el repositorio por los archivos `__tests__/A1.1.test.ts` hasta `__tests__/C9.2.test.ts`. El ZIP no contiene un backlog con nombres formales de las HU, por lo que esta Wiki conserva sus códigos y documenta solamente el comportamiento visible en código y pruebas.

---

# Integrantes y responsabilidades

| Integrante | Funcionalidades asignadas en el proyecto | HU |
|---|---|---|
| **Miguel Rey** | Cuenta y seguridad, perfil y privacidad, reportes/bloqueos/moderación | A1.1–A1.3, A2.1–A2.2, A3.1–A3.3 |
| **Miguel Ibañez Cosulich** | Descubrir estudiantes, compatibilidad académica, conexiones | B4.1–B4.2, B5.1–B5.2, B6.1–B6.2 |
| **Anderson Mesa** | Mensajería, grupos de estudio, actividades y eventos | C7.1–C7.2, C8.1–C8.2, C9.1–C9.2 |

La asignación anterior corresponde a los tres bloques funcionales A, B y C utilizados por el proyecto y sus pruebas.

---

# Historias de Usuario

El ZIP no incluye el nombre o la redacción formal de las HU. Los códigos sí existen en los archivos de prueba, por lo que se mantienen **sin inventar nombres**.

| HU | Funcionalidad | Comportamiento respaldado por el proyecto | Pruebas |
|---|---|---|---|
| `A1.1` | Cuenta y seguridad | Valida correo `@uniandes.edu.co`, rechaza Gmail y normaliza espacios/mayúsculas. | `UT-A1.1-01..03` |
| `A1.2` | Cuenta y seguridad | Vuelve a validar correos institucionales válidos e inválidos. | `UT-A1.2-01..03` |
| `A1.3` | Cuenta y seguridad | Exige dominio institucional completo y tolera espacios/mayúsculas. | `UT-A1.3-01..03` |
| `A2.1` | Perfil | El semestre debe ser entero entre 1 y 20. | `UT-A2.1-01..03` |
| `A2.2` | Privacidad | El dueño ve su perfil privado; otros no; un perfil `community` sí es visible. | `UT-A2.2-01..03` |
| `A3.1` | Moderación | Las 3 UT existentes son placeholders `expect(true)`. | `UT-A3.1-01..03` |
| `A3.2` | Moderación | Las 3 UT existentes son placeholders `expect(true)`. | `UT-A3.2-01..03` |
| `A3.3` | Moderación | Las 3 UT existentes son placeholders `expect(true)`. | `UT-A3.3-01..03` |
| `B4.1` | Descubrir | Las 3 UT existentes son placeholders `expect(true)`. | `UT-B4.1-01..03` |
| `B4.2` | Descubrir | Las 3 UT existentes son placeholders `expect(true)`. | `UT-B4.2-01..03` |
| `B5.1` | Compatibilidad | Objetivo válido: no vacío y máximo 300 caracteres. | `UT-B5.1-01..03` |
| `B5.2` | Compatibilidad | Valida actualización de objetivos y rechaza vacío. | `UT-B5.2-01..03` |
| `B6.1` | Conexiones | `isAuthorizedOwner` acepta propietario=actor y rechaza actor distinto. | `UT-B6.1-01..03` |
| `B6.2` | Conexiones | Repite la regla de autorización propietario/actor. | `UT-B6.2-01..03` |
| `C7.1` | Mensajería | Normaliza texto y limita mensajes a 2000 caracteres. | `UT-C7.1-01..03` |
| `C7.2` | Mensajería | Solo el autor puede editar y no puede editar un mensaje eliminado. | `UT-C7.2-01..03` |
| `C8.1` | Grupos | Calcula cupos disponibles sin valores negativos. | `UT-C8.1-01..03` |
| `C8.2` | Grupos | Permite unirse solo si hay cupos. | `UT-C8.2-01..03` |
| `C9.1` | Eventos | Valida autorización cuando propietario y actor coinciden. | `UT-C9.1-01..03` |
| `C9.2` | Eventos | Libera cupo al salir del estado `confirmed`. | `UT-C9.2-01..03` |

Las funcionalidades A3 y B4 tienen cobertura funcional adicional en pruebas de regresión, aunque esos casos no usan identificadores `UT-A3...` o `UT-B4...`.

---

# Funcionalidades

| Funcionalidad | HU | Implementación real | Pruebas relacionadas |
|---|---|---|---|
| Cuenta y seguridad | A1.1–A1.3 | Login, registro, cambio de correo/contraseña y desactivación. | UT A1 + `directory.regression.test.ts` |
| Perfil y privacidad | A2.1–A2.2 | Datos personales, semestre, intereses, privacidad y foto. | UT A2 + `directory` + `forms` |
| Moderación | A3.1–A3.3 | Selección de usuario a reportar/bloquear, lista de bloqueados y panel de reportes. | UT A3 (placeholders) + `moderation.regression.test.tsx` |
| Descubrir estudiantes | B4.1–B4.2 | Búsqueda por nombre/carrera/intereses, perfiles públicos y solicitudes. | UT B4 (placeholders) + `directory.regression.test.ts` |
| Compatibilidad académica | B5.1–B5.2 | Puntaje por objetivo, intereses, carrera y semestre; reconoce videojuegos. | UT B5 + `compatibility.regression.test.ts` |
| Conexiones | B6.1–B6.2 | Enviar, aceptar, rechazar/cancelar solicitudes y eliminar amistad. | UT B6 + `directory.regression.test.ts` |
| Mensajería | C7.1–C7.2 | Chat compartido, envío, edición y eliminación de mensajes propios. | UT C7 + `messages.regression.test.ts` |
| Grupos de estudio | C8.1–C8.2 | Crear, editar, unirse/abandonar y controlar cupos. | UT C8 + `forms.regression.test.tsx` |
| Eventos | C9.1–C9.2 | Crear/editar eventos, confirmar/cancelar asistencia y controlar cupos. | UT C9 + `forms.regression.test.tsx` |

## Límites reales

- Compatibilidad es una **simulación local por reglas**, no IA externa.
- Chat y cuentas se comparten únicamente dentro del mismo navegador/origen porque no existe servidor.

---

# Trazabilidad HU → pruebas

| HU | Prueba | Qué valida |
|---|---|---|
| A1.1 | `UT-A1.1-01..03` | Correo institucional, rechazo de Gmail, normalización. |
| A1.2 | `UT-A1.2-01..03` | Casos válidos e inválidos de correo institucional. |
| A1.3 | `UT-A1.3-01..03` | Dominio completo y normalización. |
| A2.1 | `UT-A2.1-01..03` | Semestres 1–20. |
| A2.2 | `UT-A2.2-01..03` | Visibilidad de perfiles privados/comunidad. |
| A3.1 | `UT-A3.1-01..03` | Placeholder; no valida comportamiento. |
| A3.2 | `UT-A3.2-01..03` | Placeholder; no valida comportamiento. |
| A3.3 | `UT-A3.3-01..03` | Placeholder; no valida comportamiento. |
| B4.1 | `UT-B4.1-01..03` | Placeholder; no valida comportamiento. |
| B4.2 | `UT-B4.2-01..03` | Placeholder; no valida comportamiento. |
| B5.1 | `UT-B5.1-01..03` | Objetivo no vacío y máximo 300 caracteres. |
| B5.2 | `UT-B5.2-01..03` | Objetivo actualizado válido/vacío. |
| B6.1 | `UT-B6.1-01..03` | Autorización propietario/actor. |
| B6.2 | `UT-B6.2-01..03` | Autorización propietario/actor. |
| C7.1 | `UT-C7.1-01..03` | Normalización y límite de 2000 caracteres. |
| C7.2 | `UT-C7.2-01..03` | Edición solo por el autor y no tras eliminación. |
| C8.1 | `UT-C8.1-01..03` | Cupos disponibles. |
| C8.2 | `UT-C8.2-01..03` | Regla para unirse a un grupo. |
| C9.1 | `UT-C9.1-01..03` | Autorización del propietario. |
| C9.2 | `UT-C9.2-01..03` | Liberación de cupo al cambiar asistencia. |

## Cobertura de regresión

| Archivo | Funcionalidad principal |
|---|---|
| `compatibility.regression.test.ts` | B5: ranking, videojuegos, exclusiones, idiomas y determinismo. |
| `directory.regression.test.ts` | Cuenta, perfil, directorio y conexiones. |
| `forms.regression.test.tsx` | Perfil, grupos y eventos. |
| `messages.regression.test.ts` | C7: conversación compartida y propiedad del mensaje. |
| `moderation.regression.test.tsx` | A3: usuario reportado y usuario bloqueado. |

---

# Pruebas

## Ejecución

```bash
npm test
```

También existe:

```bash
npm run test:unit
```

La configuración usa **Jest 30**, `jsdom`, `@testing-library/react` y `@testing-library/jest-dom`.

## Pruebas HU

Cada HU tiene un archivo `__tests__/<HU>.test.ts` con tres identificadores `UT-<HU>-01`, `02` y `03`.

- A1: correo institucional.
- A2: semestre y privacidad.
- A3: 9 UT existentes, pero son placeholders `expect(true)`.
- B4: 6 UT existentes, pero son placeholders `expect(true)`.
- B5: validación del objetivo de compatibilidad.
- B6: autorización propietario/actor.
- C7: mensajes y edición.
- C8: cupos y posibilidad de unirse.
- C9: autorización y liberación de cupos.

## Regresión

| Archivo | Qué comprueba |
|---|---|
| `compatibility.regression.test.ts` | Objetivos, ranking, videojuegos, inglés, exclusiones y explicaciones. |
| `directory.regression.test.ts` | Login, cuentas, perfiles, privacidad, directorio, solicitudes y amistades. |
| `forms.regression.test.tsx` | Formularios, grupos, eventos, fechas, capacidades, traducciones y fotos. |
| `messages.regression.test.ts` | Mensajes entre dos cuentas, propiedad y fusión sin duplicados. |
| `moderation.regression.test.tsx` | Usuario objetivo del reporte y del bloqueo. |

El repositorio declara **60 pruebas UT** y **49 casos de regresión**, para **109 casos** en total.

---

# Arquitectura

El proyecto usa **Next.js App Router**. Las páginas cargan clientes funcionales de `src/features`, mientras la lógica reutilizable vive en `src/lib` y `src/hooks`.

```text
uni-conecta/
├── __tests__/                 # HU y regresión
├── public/                    # logo y 6 avatares SVG
├── src/
│   ├── app/[lang]/            # rutas/páginas ES-EN
│   ├── components/            # Auth, layout y UI común
│   ├── dictionaries/          # es.json / en.json
│   ├── features/              # account, ai, chat, connections,
│   │                          # discovery, events, groups, moderation, profile
│   ├── hooks/                 # useConnections, useDirectory, useStoredState
│   └── lib/                   # auth, compatibility, directory, messages,
│                              # rules, storage, types, etc.
├── Dockerfile
├── compose.yaml
├── jest.config.js
├── package.json
└── tsconfig.json
```

## Flujo general

`page.tsx` → componente de `features` → helpers/hooks → `localStorage`.

La mensajería usa `src/lib/messages.ts`; compatibilidad usa `src/lib/compatibility.ts`; cuentas/perfiles/directorio usan `auth.ts` y `directory.ts`.

---

# Tecnologías

| Tecnología | Uso |
|---|---|
| Next.js `16.3.6` | App Router, páginas y build |
| React `19.2.0` | Interfaz y estado |
| TypeScript `5.9.3` | Tipado |
| Jest `30.2.0` | Pruebas |
| Testing Library | Pruebas de componentes/interacción |
| Tailwind CSS `4.1.14` | Dependencia de estilos del proyecto |
| Docker / Compose | Empaquetado y ejecución |
| `localStorage` | Persistencia local |

No hay backend, base de datos remota, WebSocket ni API externa de IA en el ZIP.

---

# Instalación y ejecución

Requisito indicado por el README: **Node.js 22 o posterior**.

```bash
npm ci
npm run dev
```

Abrir `http://localhost:3000`.

## Producción

```bash
npm run build
npm start
```

## Verificación

```bash
npm test
npm run typecheck
npm run build
```

Scripts reales de `package.json`:

- `dev`: `next dev`
- `build`: `next build`
- `start`: `next start`
- `typecheck`: `tsc --noEmit`
- `test:unit`: `jest`
- `test`: `jest --runInBand`

---

# Internacionalización

El proyecto maneja **español (`es`) e inglés (`en`)**.

Archivos principales:

```text
src/dictionaries/es.json
src/dictionaries/en.json
src/lib/i18n.ts
src/app/[lang]/...
```

Las rutas incluyen el segmento `[lang]` y los componentes reciben textos desde los diccionarios. Las validaciones añadidas para grupos, eventos, moderación y compatibilidad también tienen texto ES/EN.

`forms.regression.test.tsx` comprueba que una validación de formulario se muestre también en inglés; `compatibility.regression.test.ts` comprueba explicaciones/iniciadores en ambos idiomas.

---

# Persistencia

La persistencia real se implementa con `localStorage` mediante `src/lib/storage.ts` y `useStoredState`.

| Clave | Datos |
|---|---|
| `uni-conecta-auth` | sesión actual |
| `uni-conecta-users` | cuentas |
| `uni-conecta-profiles-v3` | perfiles |
| `connections-v3-${userId}` | conexiones por usuario |
| `messages-v4` | conversaciones compartidas |
| `groups-v2` | grupos |
| `group-memberships-v3-${userId}` | membresías |
| `events-v2` | eventos |
| `recommendations-v3-${userId}` | recomendaciones/descartes |
| `reports-v2` | reportes |
| `blocked-v3-${userId}` | bloqueados por usuario |

## HU dependientes

A1/A2 dependen de cuentas y perfiles; B4/B6 del directorio/conexiones; B5 de recomendaciones; C7 de `messages-v4`; C8/C9 de grupos, membresías y eventos.

Los datos no se sincronizan entre computadores o perfiles de navegador diferentes.

---

# Accesibilidad

Prácticas presentes en el código:

- `label` asociado a campos de formulario.
- `aria-invalid` y `aria-describedby` en validaciones.
- mensajes con `role="alert"` y estados con `role="status"`/`aria-live`.
- foco visible en controles.
- `Modal` cerrable con **Escape**.
- el modal mantiene el foco dentro y lo devuelve al elemento que lo abrió.
- tablas con estructura semántica.
- atributo `lang` según el idioma de la ruta.

`forms.regression.test.tsx` verifica, entre otros casos, errores dentro de diálogos y el uso de `aria-invalid`.

---

# Docker / infraestructura

Docker sí está implementado.

## Ejecución

```bash
docker compose up --build
```

`Dockerfile` usa tres etapas con `node:22-alpine`:

1. `deps`: `npm ci`.
2. `builder`: copia el proyecto y ejecuta `npm run build`.
3. `runner`: ejecuta `npm start` y expone el puerto `3000`.

`compose.yaml` construye el servicio `app` y publica `3000:3000` con `NODE_ENV=production`.

---

# Mockups y diseño de interfaz

INTEGRANTE A — Acceso y configuración de cuenta
<img width="678" height="779" alt="image" src="https://github.com/user-attachments/assets/88acb031-033c-4941-b1f6-685354a5e803" />

INTEGRANTE A — Perfil y privacidad
<img width="677" height="496" alt="image" src="https://github.com/user-attachments/assets/4ee9cb64-9e3b-4d1e-ad1b-3da437c87f02" />

INTEGRANTE A — Reportes, bloqueos y moderación
<img width="676" height="632" alt="image" src="https://github.com/user-attachments/assets/e2bcfd34-d1de-402a-bde2-0d913f115ebc" />

INTEGRANTE B — Descubrir estudiantes
<img width="680" height="743" alt="image" src="https://github.com/user-attachments/assets/791a8f33-2429-4b55-b982-c97ee998ea9c" />

INTEGRANTE B — Compatibilidad académica con IA
<img width="677" height="460" alt="image" src="https://github.com/user-attachments/assets/aff00af4-39ff-4f26-97cb-501d3ce49da9" />

INTEGRANTE B — Solicitudes y conexiones mutuas
<img width="678" height="598" alt="image" src="https://github.com/user-attachments/assets/47c19df8-be0c-4ba1-ad94-7780ba5cc655" />

INTEGRANTE C — Mensajería en tiempo real
<img width="677" height="466" alt="image" src="https://github.com/user-attachments/assets/0dd448ae-9687-4f13-98bf-c8cdbdcb85c5" />

INTEGRANTE C — Grupos de estudio
<img width="679" height="627" alt="image" src="https://github.com/user-attachments/assets/e905ef53-23d2-4dff-ae50-9adab6d41cd3" />

INTEGRANTE C — Actividades y eventos del campus
<img width="681" height="742" alt="image" src="https://github.com/user-attachments/assets/f22e6a2a-2967-4920-9ed3-d409660557c8" />

## Recursos visuales que sí existen

```text
public/logo.svg
public/student-1.svg
public/student-2.svg
public/student-3.svg
public/student-4.svg
public/student-5.svg
public/student-6.svg
```

Los avatares se usan en perfiles/directorio y aparecen en las pantallas relacionadas con A2, B4, B5, B6 y C7.

La interfaz implementada puede evidenciarse con capturas reales de las páginas de perfil, descubrir, compatibilidad, conexiones, mensajes, grupos, eventos y moderación. Si existe un Figma externo del equipo, debe agregarse aparte; no está dentro del ZIP revisado.

---

# Evidencias

Capturas recomendadas para demostrar las funcionalidades reales:

| HU | Captura | Qué debe verse |
|---|---|---|
| A1.1–A1.3 | Registro/acceso | Formulario de cuenta funcionando. |
| A2.1–A2.2 | Mi perfil | Semestre, privacidad, intereses y foto guardados. |
| A3.1–A3.3 | Moderación | Usuario seleccionado, columna **Usuario reportado** y lista de bloqueados. |
| B4.1–B4.2 | Descubrir | Búsqueda de una cuenta/perfil público. |
| B5.1–B5.2 | Compatibilidad | Objetivo `jugar videojuegos` y resultado con porcentaje/explicación. |
| B6.1–B6.2 | Conexiones | Solicitud recibida/aceptada entre dos cuentas. |
| C7.1–C7.2 | Mensajes | Cuenta A envía; cuenta B ve y responde; A ve la conversación completa. |
| C8.1–C8.2 | Grupos | Grupo creado con horario/capacidad y caso de grupo lleno. |
| C9.1–C9.2 | Eventos | Evento con cupos; confirmar ocupa cupo y cancelar lo libera. |

## Evidencias transversales

- Cambiar interfaz de español a inglés.
- Mostrar un error accesible dentro de un modal.
- Terminal con `npm test`.
- Aplicación ejecutándose con `docker compose up --build`.

---

# Conclusiones

UniConecta implementa el flujo principal de una red académica local: cuentas, perfiles, búsqueda, compatibilidad, conexiones, chat, grupos, eventos y moderación.

La trazabilidad se apoya en 20 códigos de HU y sus pruebas `UT-...`, más cinco archivos de regresión. El proyecto conserva los datos con `localStorage`, ofrece interfaz ES/EN y puede compilarse/ejecutarse con Docker.

Sus límites son claros: no existe backend, base de datos remota, mensajería en tiempo real entre equipos ni una API real de IA. La compatibilidad es un cálculo local por reglas.