# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 15:23 (hora de Ciudad de México).

## Último pronóstico: 25/12 15:23 a 16:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · lluvia 0.1 mm/h · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.73** y las **devoluciones por 0.80** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.945 | 0.967 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 0.99 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.96 | 26-34 |
| 048 Independencia - Azueta | 1 / 9 | 0.79 | 0.01 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.78 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.77 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 25 | 0.56 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 21 / 23 | 0.00 | 0.49 | 18-23 |
| 117 Londres-Nápoles | 2 / 29 | 0.44 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 4 / 55 | 0.30 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 555 (34/34) a 026 (0/14)
2. Llevar **11 bicis** de 003 (21/23) a 114 (0/23)
3. Llevar **7 bicis** de 012 (13/15) a 041 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2749 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.172 | 0.093 |
| Persistencia 0/1 | 0.172 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
