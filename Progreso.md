# Contexto y progreso del proyecto

> **Última actualización:** 2026-12-05
>
> **Cómo usar este archivo:** pegalo al empezar una sesión con cualquier IA (Claude, ChatGPT) o pasale el link si el repo es público. Se actualiza en los últimos 5 minutos de cada sesión (secciones 4, 6, 7, 8 y 9).

---

## 1. Quién soy y qué busco

- Estudiante de Ingeniería en Informática en UCSE, Rafaela, Santa Fe, Argentina.
- Objetivo: prepararme de forma constante y práctica para conseguir mi primera oportunidad laboral en programación (pasantía, trainee/junior, soporte técnico, sistemas o datos; preferentemente medio tiempo por la mañana). Presto especial atención a la Municipalidad, UCSE, empresas locales y organismos provinciales.
- Este proyecto es para aprender de verdad y para mostrar en mi portfolio.

**Lo que ya sé**
- Programación en Go (universidad).
- C# y .NET: aplicaciones de consola y programación orientada a objetos.
- Pruebas con NUnit.
- Tengo instalados SQL Server Developer y SQL Server Management Studio.
- Bases de datos: un trabajo básico en la universidad; conozco fundamentos, pero tengo temas por repasar.

**Lo que quiero profundizar**
SQL Server y diseño de bases de datos, C#/.NET para backend, APIs REST, HTML/CSS/JavaScript, conexión frontend-backend-base de datos, Git/GitHub, testing, seguridad básica y despliegue.

---

## 2. Cómo quiero que me ayuden (instrucciones para la IA)

- Explicaciones claras y progresivas, con ejercicios prácticos.
- Preguntas que me hagan razonar; revisar mis soluciones y señalar errores.
- **No darme el código terminado** si se puede construir por etapas. Primero pistas.
- Relacionar la teoría con este proyecto.
- Ayudarme a distinguir qué ya sé y qué debo reforzar.
- No asumir que no avancé solo porque no muestro el código: si cuento un avance, tomarlo como hecho.
- Ritmo: mínimo 1 hora por día, más si el día lo permite. Sin plan cerrado a meses: avance constante, y cada sesión termina con un "siguiente paso" concreto.
- Trabajo en paralelo con Claude y ChatGPT; este archivo es la fuente de verdad de dónde estoy parado.

---

## 3. El proyecto

**App web de estadísticas de fútbol amateur.**

**Usuario:** un equipo de fútbol de amigos que participa en torneos amateurs (por ejemplo, una liga de la ciudad armada con los equipos que se completen, con algún premio). El usuario es el equipo puntual que quiere usar la app.

**Datos por jugador** (según disponibilidad de la recolección de datos):
- Partidos y minutos jugados.
- Goles y asistencias.
- Tarjetas amarillas y expulsiones.
- Victorias y derrotas del equipo cuando ese jugador jugó.
- Goles en contra recibidos mientras estaba en cancha.

**Puntaje/media por posición:** a cada jugador se le calcula una media según su posición, priorizando datos distintos:
- Arquero y defensa: pesa más el porcentaje de goles recibidos.
- Mediocampista y delantero: pesan más los goles y las asistencias.

**Para qué sirve:** conocer el valor de cada jugador, plantear el mejor equipo en base a datos, o simplemente tener contabilizado lo hecho en los partidos.

---

## 4. Stack y etapas

**Stack previsto:** SQL Server · C# y .NET (API REST) · HTML, CSS y JavaScript · Git y GitHub · NUnit.

**Etapas**
- [x] 1. Definir el problema y las funcionalidades (borrador hecho; se afina en el camino)
- [ ] 2. Diseñar la estructura de la base de datos ← **estoy acá**
- [ ] 3. Backend y operaciones CRUD
- [ ] 4. Frontend
- [ ] 5. Conectar las partes
- [ ] 6. Usuarios y autenticación (si corresponde)
- [ ] 7. Probar, documentar y desplegar

---

## 5. Decisiones tomadas

| Fecha | Decisión | Motivo |
|---|---|---|
| 2026-12-05 | El usuario es un equipo de amigos (no una plataforma general de ligas) | Mantener el alcance realista para aprender y terminar |
| 2026-12-05 | Stack: SQL Server + C#/.NET + HTML/CSS/JS | Es lo que quiero profundizar y lo que más se pide laboralmente |
| 2026-12-05 | Avanzar por etapas, con ritmo mínimo de 1 h/día y sin plan cerrado | Constancia y que sea llevadero |
| 2026-12-05 | Mantener este archivo en `docs/PROGRESO.md` como contexto compartido entre IAs | Que cualquier sesión arranque sabiendo dónde estoy |

---

## 6. Decisiones pendientes y dudas abiertas

- [ ] **¿Guardar totales o eventos?** ¿Se registra "Juan hizo 2 goles en este partido" o cada gol como evento (minuto, autor, asistente)?
- [ ] **¿Qué se guarda y qué se calcula?** Por ejemplo, la media de un jugador: ¿columna o cálculo al consultar?
- [ ] **Entidad que une jugador y partido:** qué datos tiene (¿posición en ese partido? ¿minutos?).
- [ ] **Posiciones:** ¿un jugador puede tener más de una?
- [ ] **Comparar jugadores con distinta cantidad de partidos:** ¿mínimo de partidos? ¿valores por partido o por minutos en vez de totales?
- [ ] **Alcance de la v1:** propuesta a confirmar → cargar partidos y participaciones y mostrar totales (partidos, goles, asistencias, tarjetas, victorias/derrotas). El puntaje por posición queda para una segunda etapa.

---

## 7. Estado actual

- Problema, usuario y estadísticas deseadas definidos (sección 3).
- Repo creado en GitHub.
- Base de datos: todavía sin diseño. Falta el primer borrador de entidades.

---

## 8. Próximo paso

Listar las entidades (tablas candidatas) y sus atributos, en papel o en texto, sin SQL todavía. Marcar cuáles dudo si guardar o calcular. Después revisarlo con una IA y pasarlo a un diagrama.

---

## 9. Registro de sesiones

| Fecha | Qué hice | Con qué IA | Siguiente paso |
|---|---|---|---|
| 2026-12-05 | Definí el problema, el usuario y las estadísticas; creé el repo y este archivo | Claude | Listar entidades y atributos |

---

## 10. Notas de agenda

- Final de Programación el jueves 10/12. Hasta entonces el ritmo del proyecto puede ser más liviano. *(Borrar o editar esta línea cuando pase.)*
