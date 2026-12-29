# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 22:43 (hora de Ciudad de México).

## Último pronóstico: 28/12 22:43 a 23:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 27-33 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 15-20 |
| 010 Reforma - Ramírez | 0 / 27 | 0.99 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.98 | 13-15 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.69 | 27-30 |
| 026 Reforma - Versalles | 2 / 15 | 0.51 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 2 / 9 | 0.44 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 2 / 15 | 0.39 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 15 / 17 | 0.00 | 0.19 | 13-16 |
| 086 Sullivan-Insurgentes | 13 / 17 | 0.00 | 0.14 | 9-16 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (20/20) a 010 (0/27)
2. Llevar **7 bicis** de 029 (33/33) a 026 (2/15)
3. Llevar **4 bicis** de 098 (29/30) a 048 (2/9)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2993 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.178 | 0.107 |
| Persistencia | 0.168 | 0.091 |
| Persistencia 0/1 | 0.168 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
