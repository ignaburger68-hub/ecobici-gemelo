# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 09:55 (hora de Ciudad de México).

## Último pronóstico: 11/12 09:55 a 10:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 1.00 | 20-22 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.99 | 19-22 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.97 | 13-15 |
| 026 Reforma - Versalles | 11 / 13 | 0.00 | 0.92 | 10-13 |
| 117 Londres-Nápoles | 25 / 31 | 0.00 | 0.91 | 28-31 |
| 115 Roma-Dinamarca | 25 / 26 | 0.00 | 0.89 | 23-26 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.89 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 32 / 35 | 0.00 | 0.88 | 32-35 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 114 (22/22) a 041 (0/31)
2. Llevar **16 bicis** de 117 (25/31) a 256 (1/21)
3. Llevar **9 bicis** de 113 (14/15) a 086 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1741 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.206 | 0.096 |
| Persistencia | 0.204 | 0.087 |
| Persistencia 0/1 | 0.204 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
