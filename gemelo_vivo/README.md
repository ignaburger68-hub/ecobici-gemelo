# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 13:54 (hora de Ciudad de México).

## Último pronóstico: 08/12 13:54 a 14:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.1 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 1.00 | 10-13 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.98 | 19-23 |
| 113 General Prim-Versalles | 11 / 12 | 0.00 | 0.90 | 7-12 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.86 | 14-20 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.85 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.00 | 0.85 | 9-13 |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.85 | 12-16 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.80 | 25-30 |
| 020 Reforma- Río Támesis | 18 / 20 | 0.00 | 0.76 | 15-20 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (13/13) a 263 (0/29)
2. Llevar **11 bicis** de 116 (19/20) a 256 (1/20)
3. Llevar **8 bicis** de 113 (11/12) a 041 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1543 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
