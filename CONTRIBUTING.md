# Contribuir a CursarAR

## Commits

Usamos [Conventional Commits](https://www.conventionalcommits.org/):

```
<tipo>(<scope>): <descripción>

[ cuerpo opcional ]

[ footer opcional ]
```

### Tipos

| Tipo | Descripción |
|------|-------------|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `docs` | Cambios en documentación |
| `style` | Formato, indentación (sin cambio de código) |
| `refactor` | Refactorización de código |
| `perf` | Mejoras de performance |
| `test` | Agregar o modificar tests |
| `build` | Cambios en build o dependencias |
| `ci` | Cambios en CI/CD |
| `chore` | Mantenimiento general |

### Ejemplos

```bash
git commit -m "feat(auth): agregar login con Google OAuth2"
git commit -m "fix(course): corregir validación de precio negativo"
git commit -m "docs: actualizar README con nuevas dependencias"
git commit -m "refactor(enrollment): extraer lógica de descuento"
```

## Ramas

- `main` - Producción (protegida)
- `develop` - Desarrollo
- `feature/*` - Nuevas features
- `fix/*` - Correcciones
- `hotfix/*` - Correcciones urgentes

### Nomenclatura

```bash
feature/agregar-pagos-stripe
fix/corrigir-validacion-registro
hotfix/security-token-expiry
```

## Pull Requests

1. Crear branch desde `develop`
2. Implementar cambios siguiendo los estilos del proyecto
3. Agregar tests si es necesario
4. Actualizar documentación si corresponde
5. Hacer PR a `develop` con descripción clara

### Template de PR

```markdown
## Descripción
[ Qué hace este PR ]

## Tipo de cambio
- [ ] Bug fix
- [ ] Nueva feature
- [ ] Breaking change
- [ ] Documentación

## Checklist
- [ ] Tests agregados/actualizados
- [ ] Código sigue el estilo del proyecto
- [ ] Documentación actualizada
```

## Código

### Backend (Java/Spring)

- Seguir estilo de Spring Boot
- Usar inyecciones con `constructor` (Lombok `@RequiredArgsConstructor`)
- DTOs inmutables con `record`
- Validación con `@Valid` y anotaciones de Jakarta

### Frontend (React/TypeScript)

- Componentes funcionales con hooks
- Tipos explícitos (no `any`)
- Nomenclatura: PascalCase para componentes, camelCase para funciones
- Preferir composition sobre prop drilling

## Testing

```bash
# Backend
cd backend
./mvnw test

# Frontend
cd frontend
npm run test
```

## Issues

Usar templates de GitHub para:
- Bug reports
- Feature requests
- Questions
