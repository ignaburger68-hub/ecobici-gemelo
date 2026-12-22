# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 10:02 (hora de Ciudad de México).

## Último pronóstico: 22/12 10:02 a 11:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 1.00 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 1 / 32 | 0.86 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 28 / 30 | 0.00 | 0.76 | 26-30 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.69 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 2 / 20 | 0.59 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.59 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 10 | 0.01 | 0.56 | 4-10 |
| 115 Roma-Dinamarca | 22 / 24 | 0.00 | 0.51 | 19-24 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (14/14) a 041 (0/32)
2. Llevar **15 bicis** de 117 (28/30) a 555 (1/32)
3. Llevar **10 bicis** de 116 (20/23) a 256 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2513 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.049 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
