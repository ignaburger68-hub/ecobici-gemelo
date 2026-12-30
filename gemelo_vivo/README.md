# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 18:58 (hora de Ciudad de México).

## Último pronóstico: 29/12 18:58 a 19:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.3 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.77** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 8-10 |
| 086 Sullivan-Insurgentes | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.98 | 16-20 |
| 113 General Prim-Versalles | 0 / 15 | 0.97 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.94 | 23-28 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.88 | 15-19 |
| 003 Reforma - Insurgentes | 28 / 31 | 0.00 | 0.83 | 26-31 |
| 031 Hamburgo - Insurgentes | 34 / 36 | 0.00 | 0.81 | 31-36 |
| 112 Av. Morelos-Abraham González | 21 / 22 | 0.00 | 0.81 | 16-22 |
| 041 Reforma - Av. de la Repúblic | 16 / 28 | 0.00 | 0.64 | 21-28 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (19/20) a 113 (0/15)
2. Llevar **17 bicis** de 450 (27/28) a 255 (1/33)
3. Llevar **8 bicis** de 048 (10/10) a 008 (3/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3049 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
