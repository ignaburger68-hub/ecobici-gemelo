# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 10:49 (hora de Ciudad de México).

## Último pronóstico: 18/12 10:49 a 11:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.98 | 9-13 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.98 | 6-11 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.96 | 27-30 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.78 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.69 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.61 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 3 / 31 | 0.54 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 18 / 21 | 0.00 | 0.52 | 16-21 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.47 | 8-14 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (13/13) a 086 (0/16)
2. Llevar **12 bicis** de 098 (30/30) a 041 (1/30)
3. Llevar **6 bicis** de 048 (11/11) a 270 (3/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2232 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.193 | 0.106 |
| Persistencia | 0.191 | 0.096 |
| Persistencia 0/1 | 0.191 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
