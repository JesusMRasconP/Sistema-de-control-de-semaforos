# Sistema de Control de Semáforos e Integración HMI

Sistema de control industrial diseñado para la gestión sincronizada de dos semáforos mediante un temporizador maestro en Studio 5000, integrando modos de operación manual y automático, diagnóstico avanzado de fallas y un sistema de seguridad basado en niveles de acceso de operador en FactoryTalk View ME.

## Características Principales
- **Arquitectura Modular:** Estructura organizada mediante llamadas `JSR` (`Main`, `Automatico`, `Manual`, `Varios` y `Alarms`).
- **Control y Diagnóstico:** Uso de comparadores `LIM`, temporizadores (`TON`) y detección de fallas con contactos cerrados (`XIO`).
- **Gestión de Alarmas:** Enclavamiento de bits (`OTL`/`OTU`) a través de una palabra `DINT` sincronizada con el objeto *Alarm Summary* de la HMI para reconocer, silenciar y limpiar eventos en tiempo real.
- **Seguridad Industrial:** Pantalla de inicio de sesión (*Login*) con restricciones de permisos para acciones críticas de operador.

## Video demostrativo del HMI en funcionamiento
- **Link del video aqui:** https://youtu.be/GwaBdGidLAg?si=N_rhZ3dVSeduQMfN