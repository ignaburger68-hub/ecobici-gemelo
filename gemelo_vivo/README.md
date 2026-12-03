# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 11:13 (hora de Ciudad de México).

## Último pronóstico: 03/12 11:13 a 12:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 25 / 25 | 0.00 | 1.00 | 22-25 |
| 116 Londres-Roma | 18 / 18 | 0.00 | 1.00 | 16-18 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.99 | 15-18 |
| 107-108 Tolsa-Balderas | 8 / 8 | 0.01 | 0.99 | 4-8 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 9-12 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.98 | 9-13 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.94 | 14-17 |
| 010 Reforma - Ramírez | 20 / 21 | 0.00 | 0.90 | 16-21 |
| 031 Hamburgo - Insurgentes | 26 / 28 | 0.00 | 0.87 | 25-28 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 117 (25/25) a 255 (1/31)
2. Llevar **10 bicis** de 116 (18/18) a 112 (2/18)
3. Llevar **15 bicis** de 031 (26/28) a 041 (5/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1172 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.107 | 0.040 |
| Sin resincronizar | 0.231 | 0.087 |
| Persistencia | 0.235 | 0.069 |
| Persistencia 0/1 | 0.235 | 0.069 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
