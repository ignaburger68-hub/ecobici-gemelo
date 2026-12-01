# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 11:25 (hora de Ciudad de México).

## Último pronóstico: 01/12 11:24 a 12:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 22 | 1.00 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 0 / 33 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 10 | 0.96 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.90 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.80 | 11-15 |
| 118 Liverpool-Dinamarca | 14 / 15 | 0.00 | 0.77 | 11-15 |
| 031 Hamburgo - Insurgentes | 31 / 33 | 0.00 | 0.69 | 28-33 |
| 450 Ramos Arizpe- Av México Teno | 1 / 28 | 0.68 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 117 (27/29) a 555 (0/33)
2. Llevar **10 bicis** de 031 (31/33) a 012 (0/15)
3. Llevar **8 bicis** de 113 (14/15) a 255 (1/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1031 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.237 | 0.060 |
| Persistencia 0/1 | 0.237 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
