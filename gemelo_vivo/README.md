# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 02:17 (hora de Ciudad de México).

## Último pronóstico: 28/12 22:58 a 23:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.98 | 28-34 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.64 | 26-30 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.57 | 15-20 |
| 048 Independencia - Azueta | 2 / 9 | 0.49 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.38 | 12-15 |
| 026 Reforma - Versalles | 3 / 14 | 0.29 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 14 / 17 | 0.00 | 0.28 | 10-17 |
| 113 General Prim-Versalles | 4 / 15 | 0.15 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 15 / 17 | 0.00 | 0.10 | 12-16 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 029 (34/34) a 010 (0/27)
2. Llevar **5 bicis** de 098 (29/30) a 048 (2/9)
3. Llevar **7 bicis** de 260 (19/20) a 026 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2998 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.178 | 0.107 |
| Persistencia | 0.168 | 0.091 |
| Persistencia 0/1 | 0.168 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
