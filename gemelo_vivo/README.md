# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 10:20 (hora de Ciudad de México).

## Último pronóstico: 08/12 10:20 a 11:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 31 / 31 | 0.00 | 1.00 | 26-31 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 1.00 | 18-21 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 1.00 | 30-34 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 115 Roma-Dinamarca | 25 / 25 | 0.00 | 0.99 | 21-25 |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.99 | 18-20 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.98 | 0.01 | 1-8 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 031 (34/34) a 041 (1/31)
2. Llevar **12 bicis** de 116 (21/21) a 256 (0/19)
3. Llevar **9 bicis** de 117 (31/31) a 086 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1528 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.215 | 0.079 |
| Persistencia 0/1 | 0.215 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
