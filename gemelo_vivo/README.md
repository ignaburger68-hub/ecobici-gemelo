# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 07:39 (hora de Ciudad de México).

## Último pronóstico: 02/12 07:39 a 08:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 16 / 16 | 0.00 | 1.00 | 13-16 |
| 012 Río Lerma - Villalongín | 0 / 10 | 0.99 | 0.02 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.99 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 4 / 16 | 0.81 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 9 / 14 | 0.00 | 0.77 | 11-14 |
| 048 Independencia - Azueta | 3 / 9 | 0.42 | 0.01 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 8 / 30 | 0.41 | 0.00 | 0-10 |
| 010 Reforma - Ramírez | 16 / 22 | 0.00 | 0.40 | 11-22 |
| 117 Londres-Nápoles | 11 / 27 | 0.00 | 0.40 | 17-27 |
| 114 Lucerna-Abraham González | 2 / 19 | 0.39 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 118 (16/16) a 260 (4/16)
2. Llevar **8 bicis** de 113 (9/14) a 086 (0/14)
3. Llevar **7 bicis** de 117 (11/27) a 012 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1086 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.239 | 0.061 |
| Persistencia 0/1 | 0.239 | 0.061 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
