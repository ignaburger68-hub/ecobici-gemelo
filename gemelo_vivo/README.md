# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 20:31 (hora de Ciudad de México).

## Último pronóstico: 15/12 20:31 a 21:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 1.00 | 14-17 |
| 270 De la República-Ponciano Arr | 32 / 32 | 0.00 | 1.00 | 28-32 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 1.00 | 29-32 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 1.00 | 30-31 |
| 256 Gómez Farías-Sadi Carnot | 21 / 21 | 0.00 | 1.00 | 18-21 |
| 555 Ribera de San Cosme - Insurg | 35 / 35 | 0.00 | 1.00 | 34-35 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 29-30 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 1.00 | 9-11 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 18-19 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (35/35) a 107-108 (24/57)
2. Llevar **18 bicis** de 029 (32/32) a 117 (7/31)
3. Llevar **17 bicis** de 260 (19/19) a 031 (3/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2058 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.092 |
| Persistencia 0/1 | 0.199 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
