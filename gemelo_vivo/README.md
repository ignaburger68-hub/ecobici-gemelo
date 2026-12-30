# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 20:38 (hora de Ciudad de México).

## Último pronóstico: 29/12 20:38 a 21:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.77** y las **devoluciones por 0.81** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 1.00 | 11-15 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 18-20 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.76 | 28-33 |
| 031 Hamburgo - Insurgentes | 34 / 36 | 0.00 | 0.56 | 29-36 |
| 008 Reforma - General Prim | 2 / 16 | 0.45 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 4 / 27 | 0.35 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 21 | 0.33 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 5 / 10 | 0.05 | 0.15 | 2-9 |
| 026 Reforma - Versalles | 10 / 14 | 0.00 | 0.14 | 6-13 |
| 003 Reforma - Insurgentes | 26 / 30 | 0.00 | 0.13 | 19-28 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (15/15) a 010 (4/27)
2. Llevar **11 bicis** de 260 (20/20) a 008 (2/16)
3. Llevar **10 bicis** de 029 (31/33) a 259 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3056 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.166 | 0.090 |
| Persistencia 0/1 | 0.166 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
