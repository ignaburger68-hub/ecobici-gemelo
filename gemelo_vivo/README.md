# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 16:13 (hora de Ciudad de México).

## Último pronóstico: 26/12 16:13 a 17:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 24 | 0.84 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.66 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.66 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 21 / 22 | 0.00 | 0.65 | 16-22 |
| 008 Reforma - General Prim | 1 / 16 | 0.61 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 3 / 35 | 0.60 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.58 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 3 / 11 | 0.52 | 0.01 | 0-6 |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 0.41 | 12-20 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 020 (21/22) a 041 (0/31)
2. Llevar **9 bicis** de 260 (17/20) a 115 (1/24)
3. Llevar **13 bicis** de 098 (24/30) a 555 (3/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2823 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
