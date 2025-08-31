# Contribuyendo a SaludConecta 🤝

¡Gracias por tu interés en contribuir a SaludConecta! Este documento proporciona pautas para contribuir al proyecto.

## 📋 Tabla de Contenidos

- [Código de Conducta](#código-de-conducta)
- [Cómo Contribuir](#cómo-contribuir)
- [Configuración del Entorno](#configuración-del-entorno)
- [Proceso de Pull Request](#proceso-de-pull-request)
- [Estándares de Código](#estándares-de-código)
- [Reportar Bugs](#reportar-bugs)
- [Solicitar Features](#solicitar-features)

## 📜 Código de Conducta

Este proyecto adhiere a un código de conducta. Al participar, se espera que mantengas este código. Por favor reporta comportamientos inaceptables a [conduct@saludconecta.com](mailto:conduct@saludconecta.com).

## 🚀 Cómo Contribuir

### 1. Fork del Repositorio
```bash
# Fork en GitHub, luego clona tu fork
git clone https://github.com/tu-usuario/saludconecta.git
cd saludconecta

# Añade el repositorio upstream
git remote add upstream https://github.com/original-usuario/saludconecta.git
```

### 2. Configurar el Entorno
```bash
# Instalar dependencias
npm install

# Copiar configuración de ejemplo
cp .env.example .env.local

# Configurar Firebase (ver FIREBASE_SETUP.md)
# Editar .env.local con tus credenciales

# Iniciar desarrollo
npm run dev
```

### 3. Crear una Rama
```bash
# Crear rama para tu feature/fix
git checkout -b feature/nombre-descriptivo
# o
git checkout -b fix/descripcion-del-bug
```

## 🔧 Configuración del Entorno

### Prerrequisitos
- Node.js ≥ 18.0.0
- npm ≥ 9.0.0
- Cuenta de Firebase (para testing)

### Variables de Entorno
Copia `.env.example` a `.env.local` y configura:
- Credenciales de Firebase
- URLs de desarrollo
- Feature flags

## 📝 Proceso de Pull Request

### Antes de Crear un PR

1. **Asegúrate de que tu código pase todas las verificaciones:**
   ```bash
   # Verificar tipos TypeScript
   npm run type-check
   
   # Linting
   npm run lint
   
   # Formateo
   npm run format:check
   ```

2. **Actualiza tu rama con los últimos cambios:**
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

3. **Prueba tu código localmente:**
   ```bash
   npm run build
   npm run preview
   ```

### Creando el PR

1. **Haz push de tu rama:**
   ```bash
   git push origin feature/nombre-descriptivo
   ```

2. **Crea el Pull Request en GitHub:**
   - Usa un título descriptivo
   - Incluye una descripción detallada de los cambios
   - Referencia cualquier issue relacionado
   - Añade screenshots si incluye cambios visuales

### Template de PR

```markdown
## 📝 Descripción
Breve descripción de los cambios realizados.

## 🔗 Issues Relacionados
- Fixes #123
- Related to #456

## 🧪 Tipo de Cambio
- [ ] Bug fix (cambio no-breaking que soluciona un issue)
- [ ] New feature (cambio no-breaking que añade funcionalidad)
- [ ] Breaking change (fix o feature que causaría que funcionalidad existente no funcione como se esperaba)
- [ ] Documentación

## ✅ Checklist
- [ ] Mi código sigue los estándares del proyecto
- [ ] He realizado una auto-revisión de mi código
- [ ] He comentado mi código, particularmente en áreas difíciles de entender
- [ ] He realizado los cambios correspondientes a la documentación
- [ ] Mis cambios no generan nuevos warnings
- [ ] He verificado que mi fix es efectivo o que mi feature funciona

## 📸 Screenshots (si aplica)
```

## 🎨 Estándares de Código

### Estructura de Archivos
```
src/
├── components/
│   ├── screens/          # Pantallas principales
│   ├── ui/              # Componentes reutilizables
│   └── [Component].tsx  # PascalCase para componentes
├── services/            # Lógica de negocio
├── types/              # Definiciones TypeScript
└── utils/              # Funciones utilitarias
```

### Convenciones de Nomenclatura

- **Componentes**: PascalCase (`UserProfile.tsx`)
- **Hooks**: camelCase con prefijo `use` (`useAuth.ts`)
- **Utilities**: camelCase (`formatDate.ts`)
- **Constants**: SCREAMING_SNAKE_CASE (`API_ENDPOINTS.ts`)

### Estilo de Código

```typescript
// ✅ Buenas prácticas
interface UserProps {
  id: string;
  name: string;
  isActive?: boolean;
}

const UserCard: React.FC<UserProps> = ({ id, name, isActive = false }) => {
  const { user } = useAuth();
  
  return (
    <div className="p-4 rounded-lg bg-white shadow-sm">
      <h3>{name}</h3>
      {isActive && <Badge variant="success">Activo</Badge>}
    </div>
  );
};

export default UserCard;
```

### Commits
Usa [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: añadir autenticación de dos factores
fix: corregir error en calendario de citas
docs: actualizar README con instrucciones de setup
style: formatear código con prettier
refactor: reorganizar componentes de UI
test: añadir tests para componente de chat
```

## 🐛 Reportar Bugs

### Antes de Reportar
1. Busca en issues existentes
2. Intenta reproducir en la última versión
3. Verifica que no sea un problema de configuración

### Template de Bug Report
```markdown
**Describe el bug**
Descripción clara y concisa del bug.

**Para Reproducir**
Pasos para reproducir el comportamiento:
1. Ve a '...'
2. Haz click en '....'
3. Desplázate hacia abajo a '....'
4. Ve el error

**Comportamiento Esperado**
Descripción clara de lo que esperabas que pasara.

**Screenshots**
Si es aplicable, añade screenshots.

**Información del Sistema:**
 - OS: [ej. iOS]
 - Browser [ej. chrome, safari]
 - Version [ej. 22]

**Contexto Adicional**
Cualquier otro contexto sobre el problema.
```

## 💡 Solicitar Features

### Template de Feature Request
```markdown
**¿Tu feature request está relacionado con un problema?**
Descripción clara y concisa del problema.

**Describe la solución que te gustaría**
Descripción clara y concisa de lo que quieres que pase.

**Describe alternativas que hayas considerado**
Descripción de soluciones o features alternativas.

**Contexto adicional**
Cualquier otro contexto o screenshots sobre la feature request.
```

## 🏷️ Labels y Milestones

### Labels Comunes
- `bug` - Algo no está funcionando
- `feature` - Nueva funcionalidad
- `enhancement` - Mejora a funcionalidad existente
- `documentation` - Mejoras o adiciones a documentación
- `good first issue` - Bueno para newcomers
- `help wanted` - Se necesita ayuda extra
- `priority: high/medium/low` - Prioridad del issue

## 📞 Contacto

- **General**: [contact@saludconecta.com](mailto:contact@saludconecta.com)
- **Desarrollo**: [dev@saludconecta.com](mailto:dev@saludconecta.com)
- **Issues**: GitHub Issues

¡Gracias por contribuir a SaludConecta! 🙏