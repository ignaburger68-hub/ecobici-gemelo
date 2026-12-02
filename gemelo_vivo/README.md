# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 07:54 (hora de Ciudad de México).

## Último pronóstico: 02/12 07:53 a 08:53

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
| 012 Río Lerma - Villalongín | 0 / 10 | 0.99 | 0.04 | 0-5 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.98 | 0.00 | 2-10 |
| 260 Av. Juárez-Balderas | 2 / 16 | 0.96 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 1 / 30 | 0.96 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.88 | 0.01 | 0-4 |
| 113 General Prim-Versalles | 9 / 14 | 0.00 | 0.83 | 11-14 |
| 048 Independencia - Azueta | 2 / 9 | 0.76 | 0.01 | 0-4 |
| 107-108 Tolsa-Balderas | 9 / 46 | 0.75 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 11 / 26 | 0.00 | 0.57 | 18-26 |
| 010 Reforma - Ramírez | 5 / 22 | 0.56 | 0.00 | 0-11 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 117 (11/26) a 555 (1/30)
2. Llevar **8 bicis** de 113 (9/14) a 012 (0/10)
3. Llevar **9 bicis** de 263 (21/27) a 260 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1087 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.036 |
| Sin resincronizar | 0.234 | 0.082 |
| Persistencia | 0.238 | 0.061 |
| Persistencia 0/1 | 0.238 | 0.061 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
