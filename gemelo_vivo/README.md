# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 16:42 (hora de Ciudad de México).

## Último pronóstico: 03/12 16:41 a 17:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 13-16 |
| 107-108 Tolsa-Balderas | 9 / 9 | 0.02 | 0.99 | 6-9 |
| 008 Reforma - General Prim | 13 / 13 | 0.01 | 0.98 | 6-13 |
| 029 Reforma - Bucareli | 29 / 30 | 0.00 | 0.95 | 23-30 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.95 | 25-28 |
| 119 Turín-Abraham González | 22 / 23 | 0.00 | 0.91 | 14-22 |
| 010 Reforma - Ramírez | 5 / 21 | 0.68 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.05 | 0.63 | 2-12 |
| 113 General Prim-Versalles | 9 / 12 | 0.02 | 0.61 | 4-12 |
| 003 Reforma - Insurgentes | 23 / 27 | 0.00 | 0.61 | 20-27 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 086 (16/16) a 010 (5/21)
2. Llevar **17 bicis** de 029 (29/30) a 255 (2/32)
3. Llevar **7 bicis** de 107-108 (9/9) a 256 (5/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1195 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.105 | 0.041 |
| Sin resincronizar | 0.227 | 0.089 |
| Persistencia | 0.231 | 0.072 |
| Persistencia 0/1 | 0.231 | 0.072 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
