# 🤝 Convenciones de Git

## Estrategia de Ramas (Git Flow Simplificado)

```
main
 └── develop
      ├── feature/HU-01-registro-usuario
      ├── feature/HU-06-catalogo-productos
      ├── feature/HU-10-carrito-compras
      ├── fix/bug-descripcion-corta
      └── hotfix/descripcion-urgente
```

### Reglas de Ramas

| Rama | Propósito | ¿Quién hace merge? |
|------|-----------|-------------------|
| `main` | Código estable para entrega/demo | Líder del proyecto |
| `develop` | Integración continua de features | Cualquiera via PR aprobado |
| `feature/HU-XX-nombre` | Desarrollo de una historia de usuario | El responsable de la HU |
| `fix/nombre` | Corrección de bugs no urgentes | El responsable |
| `hotfix/nombre` | Corrección urgente en producción | Líder del proyecto |

---

## Convención de Commits

Seguimos el estándar **Conventional Commits**:

```
<tipo>(<scope>): <descripción corta en español>

[cuerpo opcional]

[footer: referencias a HU o issues]
```

### Tipos de Commit

| Tipo | Uso | Ejemplo |
|------|-----|---------|
| `feat` | Nueva funcionalidad | `feat(auth): agregar login con JWT` |
| `fix` | Corrección de bug | `fix(carrito): corregir cálculo de total` |
| `docs` | Documentación | `docs(wiki): actualizar requerimientos` |
| `style` | Estilos / formato | `style(catalogo): ajustar responsividad mobile` |
| `refactor` | Refactorización sin cambio funcional | `refactor(productos): extraer lógica a servicio` |
| `test` | Pruebas | `test(auth): agregar test de registro` |
| `chore` | Tareas de mantenimiento | `chore: actualizar dependencias` |

### Ejemplos Reales del Proyecto

```bash
feat(auth): implementar registro de usuario con validación
feat(productos): agregar filtros por categoría en catálogo  
feat(carrito): persistir carrito en localStorage
fix(checkout): corregir error en generación de número de pedido
docs(wiki): agregar historias de usuario Sprint 1
style(header): mejorar navbar en mobile
```

---

## Proceso de Pull Request

1. Crear rama desde `develop`: `git checkout -b feature/HU-01-registro`
2. Desarrollar y hacer commits frecuentes.
3. Abrir PR hacia `develop` con descripción clara.
4. Al menos **1 compañero** debe aprobar el PR.
5. Resolver conflictos antes del merge.
6. Eliminar la rama tras el merge.

### Template de PR

```markdown
## Descripción
Qué cambios se realizaron y por qué.

## Historia de Usuario relacionada
Cierra #HU-XX

## Cambios realizados
- [ ] Feature implementada
- [ ] Tests agregados (si aplica)
- [ ] Documentación actualizada

## Capturas de pantalla (si aplica)
```

---

## Comandos Útiles

```bash
# Clonar el repositorio
git clone https://github.com/tu-org/capstore.git

# Crear rama para nueva feature
git checkout develop
git pull origin develop
git checkout -b feature/HU-01-registro-usuario

# Subir cambios
git add .
git commit -m "feat(auth): agregar formulario de registro"
git push origin feature/HU-01-registro-usuario

# Actualizar rama con los últimos cambios de develop
git fetch origin
git rebase origin/develop
```
