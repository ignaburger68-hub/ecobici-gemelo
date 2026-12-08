# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 07:28 (hora de Ciudad de México).

## Último pronóstico: 08/12 07:28 a 08:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.5 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 15 | 1.00 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 1.00 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 13 / 15 | 0.00 | 0.96 | 13-15 |
| 555 Ribera de San Cosme - Insurg | 10 / 30 | 0.78 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.63 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 6 / 24 | 0.63 | 0.00 | 0-9 |
| 256 Gómez Farías-Sadi Carnot | 11 / 20 | 0.59 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 3 / 18 | 0.51 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 4 / 30 | 0.50 | 0.00 | 1-10 |
| 008 Reforma - General Prim | 2 / 13 | 0.48 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (13/15) a 086 (0/15)
2. Llevar **17 bicis** de 098 (26/30) a 041 (0/30)
3. Llevar **12 bicis** de 107-108 (35/57) a 555 (10/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1516 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
