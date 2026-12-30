# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 19:13 (hora de Ciudad de México).

## Último pronóstico: 29/12 19:12 a 20:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.3 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 19-27 |
| 113 General Prim-Versalles | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 0.87 | 15-20 |
| 008 Reforma - General Prim | 1 / 16 | 0.82 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.78 | 14-18 |
| 048 Independencia - Azueta | 7 / 10 | 0.01 | 0.77 | 6-10 |
| 086 Sullivan-Insurgentes | 11 / 14 | 0.00 | 0.73 | 9-14 |
| 010 Reforma - Ramírez | 2 / 24 | 0.70 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 31 / 36 | 0.00 | 0.53 | 29-36 |
| 003 Reforma - Insurgentes | 27 / 31 | 0.00 | 0.49 | 23-31 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 450 (28/28) a 113 (0/15)
2. Llevar **10 bicis** de 260 (17/20) a 008 (1/16)
3. Llevar **7 bicis** de 086 (11/14) a 010 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3050 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
