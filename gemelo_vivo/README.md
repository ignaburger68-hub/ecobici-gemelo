# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 22:29 (hora de Ciudad de México).

## Último pronóstico: 28/12 22:29 a 23:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.4 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 27 | 0.99 | 0.00 | 0-2 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 25-32 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.94 | 11-15 |
| 026 Reforma - Versalles | 1 / 15 | 0.83 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.74 | 11-17 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.67 | 27-30 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.66 | 16-21 |
| 048 Independencia - Azueta | 3 / 9 | 0.30 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 3 / 15 | 0.22 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 14 / 17 | 0.00 | 0.08 | 12-16 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (33/33) a 010 (0/27)
2. Llevar **7 bicis** de 086 (16/17) a 026 (1/15)
3. Llevar **7 bicis** de 260 (20/21) a 113 (3/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2992 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.168 | 0.091 |
| Persistencia 0/1 | 0.168 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
