# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 20:50 (hora de Ciudad de México).

## Último pronóstico: 28/12 20:50 a 21:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 1.00 | 31-34 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 1.00 | 14-17 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.98 | 14-17 |
| 010 Reforma - Ramírez | 0 / 26 | 0.95 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 0 / 15 | 0.94 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 17 / 21 | 0.00 | 0.85 | 18-21 |
| 098 Emilio Dondé-Av. Balderas | 29 / 31 | 0.00 | 0.79 | 28-31 |
| 003 Reforma - Insurgentes | 28 / 29 | 0.00 | 0.78 | 24-29 |
| 031 Hamburgo - Insurgentes | 32 / 35 | 0.00 | 0.49 | 28-35 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 086 (17/17) a 010 (0/26)
2. Llevar **10 bicis** de 029 (34/34) a 113 (0/15)
3. Llevar **14 bicis** de 260 (17/21) a 107-108 (18/57)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2985 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
