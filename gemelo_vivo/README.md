# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 13:40 (hora de Ciudad de México).

## Último pronóstico: 08/12 13:40 a 14:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.98 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 0.97 | 9-13 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.91 | 24-30 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.85 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.77 | 8-13 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.75 | 17-23 |
| 020 Reforma- Río Támesis | 18 / 20 | 0.00 | 0.70 | 15-20 |
| 555 Ribera de San Cosme - Insurg | 2 / 31 | 0.70 | 0.00 | 1-10 |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.68 | 11-16 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 098 (29/30) a 041 (2/31)
2. Llevar **8 bicis** de 026 (13/13) a 256 (0/20)
3. Llevar **9 bicis** de 116 (18/20) a 263 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1542 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.214 | 0.080 |
| Persistencia 0/1 | 0.214 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
