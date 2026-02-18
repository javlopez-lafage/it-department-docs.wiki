# Guía de Commits

Esta guía define el estándar para escribir mensajes de commit en los proyectos de TI de la empresa.  
El objetivo es mantener un historial claro, consistente y fácil de auditar.

---

## 📌 Formato del mensaje

Cada commit debe seguir la estructura:
   tipo(<área>): <descripción breve>


### Ejemplo:
-feat(api): agregar endpoint de reservas 
-fix(db): corregir error en migración de usuarios docs(readme): actualizar instrucciones de configuración

---

## 🎯 Tipos de commit

- **feat** → Nueva funcionalidad.
- **fix** → Corrección de errores.
- **docs** → Cambios en documentación.
- **style** → Ajustes de formato (espacios, indentación, etc.), sin afectar lógica.
- **refactor** → Reestructuración de código sin cambiar funcionalidad.
- **test** → Agregar o modificar pruebas.
- **chore** → Tareas de mantenimiento (dependencias, scripts, configuración).

---

## 🗂 Áreas comunes

El área indica el módulo o componente afectado. Ejemplos:

- **api** → Endpoints, controladores.
- **db** → Base de datos, migraciones, scripts SQL.
- **ui** → Interfaz de usuario.
- **infra** → Infraestructura, contenedores, servidores.
- **docs** → Documentación.

---

## 📝 Descripción breve

- Usar **imperativo**: “agregar”, “corregir”, “actualizar”.
- No exceder **50 caracteres**.
- Ser claro y específico.

- Ejemplo correcto:

       fix(api): corregir validación de token en login

- Ejemplo incorrecto:

      arreglé cositas

---

## 📚 Cuerpo del commit (opcional)

Si el cambio requiere más contexto, agrega un cuerpo separado por una línea en blanco:

feat(db): agregar tabla de auditoría
Se creó la tabla audit_log para registrar cambios críticos. Incluye triggers en usuarios y reservas.

---

## 🚀 Plantilla automática

Este repositorio incluye una plantilla (`docs/commit-template.txt`) y scripts (`setup.sh`, `setup.ps1`) para configurar Git.  
Al ejecutar el script de inicialización, cada commit abrirá VS Code con la plantilla lista para completar.

---

## ✅ Beneficios

- Historial más claro y fácil de leer.
- Auditorías y revisiones más rápidas.
- Onboarding simplificado para nuevos integrantes.
- Consistencia en todos los proyectos.