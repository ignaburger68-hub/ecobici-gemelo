# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 16:00 (hora de Ciudad de México).

## Último pronóstico: 16/12 16:00 a 17:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.4 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.99 | 15-22 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.98 | 9-13 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.96 | 0.00 | 0-8 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 0.91 | 22-30 |
| 026 Reforma - Versalles | 1 / 15 | 0.84 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 1 / 17 | 0.78 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.77 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 1 / 21 | 0.67 | 0.01 | 2-14 |
| 555 Ribera de San Cosme - Insurg | 27 / 34 | 0.00 | 0.66 | 28-34 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.66 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (22/22) a 041 (0/29)
2. Llevar **8 bicis** de 113 (13/13) a 026 (1/15)
3. Llevar **11 bicis** de 555 (27/34) a 020 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2110 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
