# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 12:07 (hora de Ciudad de México).

## Último pronóstico: 01/12 12:07 a 13:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 0 / 10 | 1.00 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.99 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 22 | 0.99 | 0.00 | 0-2 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.98 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.92 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.90 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 3 / 32 | 0.89 | 0.00 | 0-2 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 22 | 0.83 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 031 (31/32) a 270 (0/30)
2. Llevar **14 bicis** de 117 (23/28) a 555 (3/32)
3. Llevar **10 bicis** de 114 (17/21) a 256 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1034 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.060 |
| Persistencia 0/1 | 0.238 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
