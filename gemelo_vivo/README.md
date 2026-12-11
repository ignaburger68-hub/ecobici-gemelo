# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 18:30 (hora de Ciudad de México).

## Último pronóstico: 10/12 18:29 a 19:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 29 / 30 | 0.00 | 1.00 | 28-30 |
| 048 Independencia - Azueta | 8 / 8 | 0.02 | 1.00 | 4-8 |
| 020 Reforma- Río Támesis | 0 / 15 | 0.98 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.98 | 30-33 |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 0.97 | 17-20 |
| 008 Reforma - General Prim | 14 / 14 | 0.01 | 0.94 | 6-14 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.87 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 21 / 28 | 0.00 | 0.84 | 24-28 |
| 115 Roma-Dinamarca | 2 / 20 | 0.83 | 0.00 | 0-9 |
| 114 Lucerna-Abraham González | 3 / 22 | 0.81 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (29/30) a 114 (3/22)
2. Llevar **15 bicis** de 029 (31/33) a 115 (2/20)
3. Llevar **12 bicis** de 260 (17/20) a 020 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1706 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.206 | 0.085 |
| Persistencia 0/1 | 0.206 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
