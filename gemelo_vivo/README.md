# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 18:14 (hora de Ciudad de México).

## Último pronóstico: 09/12 18:14 a 19:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.7 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 1 / 29 | 1.00 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 11 | 1.00 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 19 | 1.00 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 14 | 1.00 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 16 | 0.99 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 1 / 28 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 0 / 8 | 0.98 | 0.13 | 0-7 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.92 | 16-19 |
| 010 Reforma - Ramírez | 1 / 23 | 0.91 | 0.00 | 1-7 |
| 255 José Rosas Moreno-Guillermo  | 1 / 28 | 0.90 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (18/19) a 031 (1/29)
2. Llevar **14 bicis** de 107-108 (38/55) a 115 (1/16)
3. Llevar **15 bicis** de 107-108 (38/55) a 020 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1633 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.211 | 0.082 |
| Persistencia 0/1 | 0.211 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
