# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 21:48 (hora de Ciudad de México).

## Último pronóstico: 17/12 21:48 a 22:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.5 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.83** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 041 Reforma - Av. de la Repúblic | 32 / 32 | 0.00 | 1.00 | 28-32 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 29-33 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 8-10 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-4 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.85 | 19-23 |
| 026 Reforma - Versalles | 1 / 15 | 0.83 | 0.00 | 0-2 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 086 (17/17) a 115 (0/24)
2. Llevar **11 bicis** de 041 (32/32) a 026 (1/15)
3. Llevar **18 bicis** de 555 (29/35) a 010 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2206 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.195 | 0.106 |
| Persistencia | 0.193 | 0.096 |
| Persistencia 0/1 | 0.193 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
