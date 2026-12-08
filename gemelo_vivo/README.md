# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 07:42 (hora de Ciudad de México).

## Último pronóstico: 08/12 07:42 a 08:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 15 / 15 | 0.00 | 1.00 | 12-15 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 1.00 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 8 / 30 | 0.85 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.72 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 11 / 20 | 0.62 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 2 / 18 | 0.61 | 0.00 | 1-7 |
| 270 De la República-Ponciano Arr | 9 / 31 | 0.54 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 8 / 16 | 0.53 | 0.01 | 0-8 |
| 113 General Prim-Versalles | 1 / 14 | 0.52 | 0.06 | 2-11 |
| 020 Reforma- Río Támesis | 2 / 17 | 0.47 | 0.03 | 0-11 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 118 (15/15) a 041 (0/30)
2. Llevar **17 bicis** de 098 (26/30) a 555 (8/30)
3. Llevar **5 bicis** de 115 (7/24) a 256 (11/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1517 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.044 |
| Sin resincronizar | 0.214 | 0.093 |
| Persistencia | 0.216 | 0.079 |
| Persistencia 0/1 | 0.216 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
