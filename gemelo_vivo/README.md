# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 07:24 (hora de Ciudad de México).

## Último pronóstico: 16/12 07:24 a 08:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.4 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.02 | 0.99 | 4-10 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.03 | 0.99 | 4-13 |
| 008 Reforma - General Prim | 0 / 17 | 0.98 | 0.00 | 1-7 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.91 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.85 | 0.01 | 0-5 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.79 | 11-14 |
| 031 Hamburgo - Insurgentes | 1 / 34 | 0.74 | 0.00 | 2-13 |
| 113 General Prim-Versalles | 6 / 11 | 0.00 | 0.50 | 6-11 |
| 085 Rosas Moreno - Sullivan | 5 / 11 | 0.44 | 0.04 | 0-7 |
| 020 Reforma- Río Támesis | 10 / 17 | 0.01 | 0.39 | 8-17 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (12/14) a 041 (2/29)
2. Llevar **7 bicis** de 012 (14/14) a 086 (2/14)
3. Llevar **5 bicis** de 048 (11/11) a 031 (1/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2074 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
