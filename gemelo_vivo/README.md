# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 21:18 (hora de Ciudad de México).

## Último pronóstico: 28/12 21:18 a 22:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.85** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.98 | 13-17 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.94 | 17-20 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.89 | 28-30 |
| 029 Reforma - Bucareli | 32 / 34 | 0.00 | 0.71 | 31-34 |
| 113 General Prim-Versalles | 1 / 15 | 0.71 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 27 | 0.68 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.59 | 11-15 |
| 031 Hamburgo - Insurgentes | 32 / 34 | 0.00 | 0.54 | 27-34 |
| 008 Reforma - General Prim | 15 / 17 | 0.00 | 0.31 | 13-17 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (19/20) a 026 (0/15)
2. Llevar **10 bicis** de 086 (17/17) a 010 (1/27)
3. Llevar **9 bicis** de 098 (29/30) a 113 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2987 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
