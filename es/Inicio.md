[[English|Home]] · **Español**

# AtmosBlock

AtmosBlock detecta y clasifica **bloqueos atmosféricos** en campos de geopotencial en 500 hPa (Z500)
de forma determinista, y ofrece un portal web para lanzar el análisis bajo demanda sobre datos del
reanálisis ERA5.

Tiene dos partes:

- **FAST-IBAN**: el núcleo científico, escrito en C con OpenMP y MPI. Busca altas y bajas candidatas
  muestreando cada punto sobre círculos máximos y clasifica patrones Omega y Rex.
- **El portal**: un cliente web en React y una API en NestJS, con servicios de Python que descargan
  ERA5 de Copernicus, ejecutan FAST-IBAN y dibujan los mapas.

## Por dónde seguir

| Quiero… | Ir a |
|---|---|
| Entender el método en pocos minutos | [[Metodo]] |
| Saber en qué se está trabajando | [[Estado]] |
| Compilarlo, probarlo o ejecutarlo | [[Pruebas]] |
| Leer la descripción completa, la arquitectura y cómo citar | [README](https://github.com/Victor-Hndz/AtmosBlock-WebPortal/blob/main/README.es.md) |
| Ver las mediciones de rendimiento | [docs/benchmark.md](https://github.com/Victor-Hndz/AtmosBlock-WebPortal/blob/main/docs/benchmark.md) |
| Informar de un problema o preguntar | [Issues](https://github.com/Victor-Hndz/AtmosBlock-WebPortal/issues) |

> Esta wiki recoge resúmenes y notas del proyecto. La documentación técnica que debe ir al día con el
> código está en el repositorio (`README.es.md` y `docs/`), donde cada cambio se revisa.
