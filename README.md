# Seguimiento UPC Capilla - Proyecto Integrador 2025

Este repositorio contiene el desarrollo del proyecto integrador del segundo cuatrimestre 2025 en la UPC - Sede Capilla del Monte.

## Descripción
El proyecto busca articular los conocimientos de los alumnos de los tres años de la carrera, integrando el diseño de base de datos, desarrollo de aplicaciones web y validación de software en una solución completa.

## Objetivos
- Desarrollar una aplicación web para el seguimiento académico y administrativo.
- Integrar el trabajo de los distintos espacios curriculares.
- Fomentar el trabajo colaborativo y el aprendizaje transversal.

## Participantes y Espacios Curriculares
### 1er año
- **Base de datos II:** Diseño de la base de datos PostgreSQL.
- **Diseño y arquitectura de despliegue:** Despliegue de la solución.

### 2do año
- **Programación II:** Desarrollo en JavaScript/TypeScript de la aplicación.

### 3er año
- **Validación de programas:** Desarrollo de tests manuales y automáticos.
- **Diseño de Interfaces:** Diseño de las pantallas.

## Estructura del Proyecto
```
/
├── src/
│   ├── backend/      # Lógica de negocio y API (Node.js/TypeScript)
│   ├── frontend/     # Interfaz de usuario (React/TypeScript)
├── db/               # Scripts y documentación de la base de datos (PostgreSQL)
├── docs/             # Documentación general del proyecto
├── qa/               # Pruebas manuales y automáticas
├── ui/               # Recursos de diseño de interfaces
├── README.md         # Descripción general del proyecto
└── .gitignore        # Archivos y carpetas ignorados por git
```

Cada espacio curricular es responsable de los archivos y carpetas correspondientes a su área de trabajo.

## Tecnologías Utilizadas
- **Backend:** Node.js, TypeScript
- **Frontend:** React, TypeScript
- **Base de datos:** PostgreSQL
- **Testing:** Jest, Cypress
- **Herramientas de diseño:** Figma, Draw.io

## Instrucciones de Uso
1. Clonar el repositorio:
   ```powershell
   git clone https://github.com/diguardia/seguimiento-upc-capilla.git
   ```
2. Instalar dependencias en los subproyectos (`src/backend`, `src/frontend`):
   ```powershell
   cd src/backend; npm install
   cd ../frontend; npm install
   ```
3. Configurar la base de datos PostgreSQL usando los scripts en `db/`.
4. Ejecutar el backend y frontend según las instrucciones de sus respectivos README.md.

## Contribución
Las contribuciones deben seguir las pautas de cada espacio curricular. Para sugerencias o mejoras, crear un issue o pull request.

## Licencia
Este proyecto es de uso académico y colaborativo en la UPC. Para otros usos, consultar con los coordinadores.

---