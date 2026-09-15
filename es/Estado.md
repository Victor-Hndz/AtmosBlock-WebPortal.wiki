[[English|Status]] · **Español**

# Estado del proyecto

*Última actualización: septiembre de 2026*

## Hoja de ruta

| Etapa | Objetivo | Estado |
|---|---|---|
| 0 | Red de seguridad: tests de regresión, comprobaciones de determinismo, integración continua | ✅ Hecho |
| 1 | Correcciones del núcleo y base de seguridad del portal | ✅ Hecho |
| 2 | Rendimiento y endurecimiento | ✅ Hecho |
| — | Consolidación antes de la etapa 3 | 🔄 En curso |
| 3 | Generalización: ambos hemisferios, régimen polar, parámetros configurables, máscaras CF-NetCDF | ⏭️ Siguiente |
| 4 | Seguimiento temporal de episodios (TempestExtremes) y portal desplegable | 📅 Previsto |
| 5 | Validación frente a índices de bloqueo establecidos y despliegue público | 📅 Previsto |

## En qué se trabaja ahora

- Validación de principio a fin del portal completo tras los cambios de la etapa 2.
- Tests automáticos del portal en navegador.
- Que las peticiones del portal usen las versiones OpenMP y MPI del núcleo.
- Pequeñas correcciones pendientes y tests de integración en el CI.

## Completado recientemente (etapa 2)

**Núcleo científico**

- Escalado OpenMP corregido. En un caso ERA5 de 60 pasos con 12 hilos, el tiempo bajó de unos 10 s a
  unos 5 s.
- Lectura de la entrada paso a paso: la memoria pico pasó de 75 MB a menos de 30 MB.
- Versiones MPI e híbrida MPI + OpenMP corregidas y cubiertas por tests de determinismo. Con 12
  procesos, el mismo caso tarda unos 2,6 s.
- Coste de cálculo medido frente a TempestExtremes en las mismas condiciones.

**Portal**

- El rol del usuario se lee de la base de datos en cada petición.
- CORS limitado a una lista blanca y cabeceras de seguridad añadidas.
- Limitación de peticiones, sobre todo en la autenticación.
- Documentación de la API desactivada en producción.
- Endpoint de estado (health check).
- Los errores del pipeline se notifican al usuario en lugar de dejar las peticiones esperando.

Mediciones detalladas: [docs/benchmark.md](https://github.com/Victor-Hndz/AtmosBlock-WebPortal/blob/main/docs/benchmark.md).
