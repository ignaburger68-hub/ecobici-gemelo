# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 17:45 (hora de Ciudad de México).

## Último pronóstico: 09/12 17:45 a 18:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.7 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 15 | 1.00 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 10 | 0.99 | 0.01 | 0-3 |
| 031 Hamburgo - Insurgentes | 1 / 29 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 22 | 0.98 | 0.00 | 0-6 |
| 116 Londres-Roma | 18 / 18 | 0.01 | 0.97 | 8-18 |
| 008 Reforma - General Prim | 1 / 15 | 0.96 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.92 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 16 / 19 | 0.00 | 0.90 | 17-19 |
| 255 José Rosas Moreno-Guillermo  | 1 / 27 | 0.84 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 8 | 0.79 | 0.10 | 0-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (16/19) a 031 (1/29)
2. Llevar **11 bicis** de 116 (18/18) a 115 (0/15)
3. Llevar **11 bicis** de 107-108 (36/54) a 008 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1631 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
