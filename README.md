# Navaja Labs

**Una navaja suiza de proyectos de código abierto.** Creamos herramientas para sistemas, runtimes y experimentos de software, con la intención de que las personas puedan explorarlos, aprender de ellos, utilizarlos y contribuir.

Navaja Labs reúne proyectos independientes. Cada repositorio mantiene su propio alcance, documentación, calendario de desarrollo y licencia.

## Proyectos

| Proyecto | Descripción | Tecnologías | Licencia | Estado |
|---|---|---|---|---|
| [Linux Optimizer](https://github.com/Navaja-Labs/Linux-Optimizer) | Herramienta Linux para inspeccionar el sistema y preparar diagnósticos, análisis de compatibilidad y ajustes opcionales de energía y gaming. | Java 21, Maven y herramientas del ecosistema Linux | GPL-3.0 | Desarrollo temprano · 0.1.0-SNAPSHOT |
| [Luau Runtime](https://github.com/Navaja-Labs/Luau-Runtime) | Runtime y entorno de simulación inspirado en Roblox, construido alrededor del intérprete Luau, con sistemas de Instances, Services, Signals, Tasks, física y administración de recursos. | Luau y Python | No especificada actualmente | En desarrollo · rama `Runtime` |
| [FR-OS](https://github.com/Navaja-Labs/FR-OS) | Proyecto experimental de sistema operativo/entorno de escritorio fan-made, con actualizaciones continuas y documentación principalmente en español. | Rust | MIT | Beta · rolling updates |

> Los estados describen la información publicada en cada repositorio y pueden cambiar. Consulta siempre su README, ramas y pruebas más recientes antes de utilizar una versión.

## Empezar

1. Explora el repositorio del proyecto que te interese.
2. Lee su `README.md` para conocer el propósito, los requisitos, las limitaciones y las instrucciones disponibles.
3. Revisa la licencia del proyecto antes de reutilizar o redistribuir su código.
4. Consulta sus issues y pull requests para conocer el trabajo en curso.

## Cómo contribuir

¡Las contribuciones son bienvenidas! Antes de abrir un cambio, revisa la guía correspondiente:

- [Linux Optimizer — CONTRIBUTING.md](https://github.com/Navaja-Labs/Linux-Optimizer/blob/main/CONTRIBUTING.md)
- [Luau Runtime — CONTRIBUTING.md](https://github.com/Navaja-Labs/Luau-Runtime/blob/Runtime/CONTRIBUTING.md)
- [FR-OS](https://github.com/Navaja-Labs/FR-OS): actualmente no tiene una guía `CONTRIBUTING.md`; consulta su README y abre una discusión o issue antes de proponer cambios grandes.

En general, procura que cada pull request tenga un objetivo claro, documentación cuando sea necesaria y pruebas acordes al proyecto. No incluyas credenciales, tokens, datos personales ni archivos generados que no correspondan.

## Seguridad y uso responsable

Los proyectos pueden interactuar con el sistema, ejecutar código o encontrarse en etapas experimentales. Revisa el código y las instrucciones antes de ejecutarlos, haz copias de seguridad cuando corresponda y prueba los cambios en un entorno adecuado.

- **Linux Optimizer:** sus operaciones de optimización deben ser explícitas y autorizadas por la persona usuaria. No se garantizan mejoras concretas de rendimiento.
- **Luau Runtime:** las funciones simuladas no deben confundirse con una implementación oficial o completa de Roblox. Consulta la documentación sobre compatibilidad y límites del entorno.
- **FR-OS:** se encuentra en beta; no debe considerarse un sistema estable para uso crítico.

Para reportar una vulnerabilidad, evita publicar detalles explotables en un issue público. Utiliza la función privada de reporte de vulnerabilidades de GitHub si está habilitada en el repositorio.

## Licencias

Cada proyecto conserva su propia licencia:

- Linux Optimizer: [GNU GPL v3.0](https://github.com/Navaja-Labs/Linux-Optimizer/blob/main/LICENSE).
- FR-OS: [MIT](https://github.com/Navaja-Labs/FR-OS/blob/General/LICENSE).
- Luau Runtime: no se encontró un archivo de licencia en la raíz del repositorio al revisar esta documentación. Añade y publica una licencia antes de indicar permisos de reutilización o redistribución.

Si una licencia no está publicada, no asumas que el proyecto es de dominio público ni que puede reutilizarse sin restricciones.
