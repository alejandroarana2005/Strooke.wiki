# 📊 Gestión de Riesgos

## Matriz de Riesgos del Proyecto

### Escala de Evaluación

| Probabilidad | Valor | Impacto | Valor |
|-------------|-------|---------|-------|
| Alta | 3 | Alto | 3 |
| Media | 2 | Medio | 2 |
| Baja | 1 | Bajo | 1 |

**Nivel de Riesgo = Probabilidad × Impacto**
- 🔴 **7-9:** Riesgo Crítico (acción inmediata)
- 🟡 **4-6:** Riesgo Moderado (monitorear activamente)
- 🟢 **1-3:** Riesgo Bajo (monitorear periódicamente)

---

## Tabla de Riesgos

| ID | Riesgo | Prob. | Impacto | Nivel | Estrategia de Mitigación | Responsable |
|----|--------|-------|---------|-------|--------------------------|-------------|
| R-01 | Miembro del equipo no puede continuar en el proyecto | Media (2) | Alto (3) | 🔴 6 | Documentar todo el código. Cada módulo conocido por al menos 2 personas. Distribución equitativa desde el inicio. | Líder |
| R-02 | Atrasos por complejidad técnica subestimada | Alta (3) | Medio (2) | 🔴 6 | Definir MVP por sprint. Priorizar funcionalidades críticas. Reducir alcance si hay retraso. | Líder |
| R-03 | Conflictos de merge en Git | Alta (3) | Medio (2) | 🔴 6 | Comunicar cambios al equipo. Hacer merges frecuentes desde `develop`. Ramas pequeñas y específicas. | Todo el equipo |
| R-04 | Pérdida de datos del proyecto (sin backup) | Baja (1) | Alto (3) | 🟡 3 | Usar GitHub como respaldo principal. Commits frecuentes. No trabajar solo en local por más de 1 día. | Todo el equipo |
| R-05 | Integración frontend-backend con errores de CORS o API | Media (2) | Medio (2) | 🟡 4 | Definir contrato de API (rutas + formatos) antes de desarrollar. Probar endpoints con Postman/Thunder Client. | Líder + Backend |
| R-06 | Base de datos mal diseñada requiere reestructuración | Baja (1) | Alto (3) | 🟡 3 | Revisar el modelo ER antes de implementar. Usar migraciones desde el inicio para facilitar cambios. | BD/QA |
| R-07 | Falta de tiempo para pruebas | Alta (3) | Medio (2) | 🔴 6 | Reservar los últimos 2 días de cada sprint para pruebas. QA prueba en paralelo al desarrollo cuando sea posible. | BD/QA |
| R-08 | Interfaz no es responsiva en dispositivos reales | Media (2) | Medio (2) | 🟡 4 | Usar Tailwind CSS desde el inicio con breakpoints. Probar en DevTools y en dispositivo real. | Frontend |
| R-09 | Credenciales sensibles expuestas en el repositorio | Baja (1) | Alto (3) | 🟡 3 | Usar `.env` siempre. Agregar `.env` al `.gitignore` desde el día 1. Usar `.env.example` como plantilla. | Todo el equipo |
| R-10 | Falta de comunicación entre integrantes | Media (2) | Alto (3) | 🔴 6 | Daily asíncrono en GitHub o WhatsApp. Reunión semanal fija. Canal de comunicación definido. | Líder |

---

## Plan de Contingencia por Riesgo Crítico

### R-01: Miembro abandona el proyecto
1. Documentar el estado actual de sus tareas.
2. Redistribuir tareas entre los 3 restantes.
3. Reducir el alcance del sprint si es necesario.
4. Informar al docente sobre el cambio.

### R-02: Atraso por complejidad técnica
1. Identificar cuáles HUs son el MVP mínimo del entregable.
2. Dejar las funcionalidades secundarias (Media/Baja prioridad) para después.
3. Solicitar asesoría al docente si el bloqueo es técnico.

### R-03: Conflictos graves de Git
1. No forzar push nunca (`git push --force` está prohibido en `main` y `develop`).
2. El líder resuelve los conflictos críticos.
3. En caso extremo, crear una rama nueva desde el último commit estable.

### R-10: Comunicación rota
1. Establecer protocolo: si alguien no responde en 24h, el líder escala.
2. Todas las decisiones importantes quedan documentadas en GitHub (comentarios en PRs/Issues).
