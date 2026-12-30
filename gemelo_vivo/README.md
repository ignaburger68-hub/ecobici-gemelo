# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 14:56 (hora de Ciudad de México).

## Último pronóstico: 30/12 14:56 a 15:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 6-11 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.98 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 10-15 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.97 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.95 | 0.01 | 0-9 |
| 031 Hamburgo - Insurgentes | 35 / 36 | 0.00 | 0.93 | 29-36 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.64 | 26-31 |
| 555 Ribera de San Cosme - Insurg | 24 / 31 | 0.00 | 0.47 | 18-29 |
| 010 Reforma - Ramírez | 3 / 27 | 0.47 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 031 (35/36) a 256 (0/23)
2. Llevar **7 bicis** de 048 (11/11) a 041 (0/27)
3. Llevar **6 bicis** de 012 (15/15) a 086 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3103 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.164 | 0.089 |
| Persistencia 0/1 | 0.164 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
