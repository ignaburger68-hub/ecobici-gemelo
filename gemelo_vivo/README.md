# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 02:04 (hora de Ciudad de México).

## Último pronóstico: 18/12 22:59 a 23:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 30 / 30 | 0.00 | 1.00 | 26-30 |
| 008 Reforma - General Prim | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.98 | 16-20 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.97 | 25-31 |
| 098 Emilio Dondé-Av. Balderas | 26 / 27 | 0.00 | 0.73 | 24-27 |
| 115 Roma-Dinamarca | 1 / 22 | 0.67 | 0.00 | 0-3 |
| 119 Turín-Abraham González | 26 / 28 | 0.00 | 0.64 | 24-28 |
| 026 Reforma - Versalles | 1 / 12 | 0.59 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.41 | 0.00 | 1-7 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.38 | 5-10 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 041 (30/30) a 115 (1/22)
2. Llevar **8 bicis** de 260 (20/20) a 008 (0/14)
3. Llevar **6 bicis** de 029 (31/31) a 026 (1/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2287 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
