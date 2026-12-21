# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 17:50 (hora de Ciudad de México).

## Último pronóstico: 21/12 17:50 a 18:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 1.00 | 10-15 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 1.00 | 17-18 |
| 555 Ribera de San Cosme - Insurg | 25 / 29 | 0.00 | 0.98 | 27-29 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.97 | 11-18 |
| 008 Reforma - General Prim | 0 / 16 | 0.96 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 27 / 28 | 0.00 | 0.95 | 25-28 |
| 450 Ramos Arizpe- Av México Teno | 26 / 29 | 0.00 | 0.94 | 27-29 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.78 | 6-10 |
| 118 Liverpool-Dinamarca | 3 / 18 | 0.73 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 26 | 0.57 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (25/29) a 010 (2/26)
2. Llevar **13 bicis** de 260 (17/18) a 118 (3/18)
3. Llevar **11 bicis** de 086 (15/15) a 008 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2475 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.095 |
| Persistencia 0/1 | 0.187 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
