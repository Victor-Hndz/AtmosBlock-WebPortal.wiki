[[English|Method]] · **Español**

# El método en breve

## ¿Qué es un bloqueo atmosférico?

Un bloqueo es un sistema de altas presiones amplio y casi estacionario que interrumpe durante días o
semanas el flujo habitual de oeste a este en latitudes medias y altas. Desvía las borrascas y se asocia
a olas de calor, episodios fríos y sequías persistentes. No hay una definición única aceptada. Los
índices difieren en la variable que usan (altura geopotencial, vorticidad potencial, actividad de
ondas) y en los rasgos que exigen, así que a menudo discrepan en los episodios que detectan.

## Qué hace distinto FAST-IBAN

**Escala de muestreo física.** Alrededor de cada punto candidato se trazan 64 rayos de 500 km sobre
círculos máximos. Un punto es candidato a alta (baja) si al menos el 90 % de los extremos de los rayos
tienen Z500 menor (mayor). Los índices de gradiente comparan Z500 a un desplazamiento fijo en latitud
(p. ej., 15°), que no existe cerca del polo. Una distancia medida sobre la superficie terrestre no tiene
esa limitación.

**Forma del patrón.** Los candidatos se agrupan en clusters, y las altas se emparejan con las bajas
vecinas mediante contornos cerrados y direcciones:

| Patrón | Configuración |
|---|---|
| **Omega** | Una alta flanqueada por dos bajas, con forma de letra griega Ω |
| **Rex** | Un dipolo alta–baja |

La mayoría de índices solo comprueban que el flujo se invierte o persiste; la morfología es lo que
hace que un predictor reconozca el patrón como un bloqueo.

**Determinismo.** La misma entrada produce una salida idéntica bit a bit con cualquier número de
hilos o procesos MPI. Se comprueba automáticamente en cada cambio.

## Lo que no es

- **No es un índice nuevo que compita con los establecidos.** Pretende ser una implementación
  transparente, rápida y reproducible con la que compararlos.
- **No es un sistema de predicción.** Diagnostica los campos que recibe.
- **Todavía no hace seguimiento.** Trabaja sobre campos instantáneos; el seguimiento temporal de los
  episodios está previsto (ver [[Estado]]).

Descripción completa del método y referencias: [README](https://github.com/Victor-Hndz/AtmosBlock-WebPortal/blob/main/README.es.md#método).
