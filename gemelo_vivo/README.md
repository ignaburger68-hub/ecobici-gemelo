# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 17:55 (hora de Ciudad de México).

## Último pronóstico: 16/12 17:54 a 18:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 31-33 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 9-16 |
| 112 Av. Morelos-Abraham González | 0 / 19 | 0.94 | 0.00 | 1-10 |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.93 | 0.07 | 1-9 |
| 116 Londres-Roma | 20 / 21 | 0.00 | 0.93 | 16-21 |
| 260 Av. Juárez-Balderas | 16 / 20 | 0.00 | 0.93 | 18-20 |
| 119 Turín-Abraham González | 27 / 28 | 0.00 | 0.91 | 22-28 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.88 | 0.00 | 3-16 |
| 113 General Prim-Versalles | 11 / 12 | 0.07 | 0.85 | 2-11 |
| 118 Liverpool-Dinamarca | 15 / 16 | 0.00 | 0.74 | 8-16 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (33/33) a 115 (3/21)
2. Llevar **13 bicis** de 086 (16/16) a 041 (0/30)
3. Llevar **13 bicis** de 260 (16/20) a 010 (2/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2118 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
