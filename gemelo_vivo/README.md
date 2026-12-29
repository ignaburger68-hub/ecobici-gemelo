# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 22:15 (hora de Ciudad de México).

## Último pronóstico: 28/12 22:15 a 23:15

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
| 026 Reforma - Versalles | 0 / 15 | 1.00 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 25-32 |
| 113 General Prim-Versalles | 1 / 15 | 0.71 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.50 | 11-17 |
| 048 Independencia - Azueta | 2 / 9 | 0.43 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.42 | 15-21 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.36 | 26-30 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.24 | 10-15 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.12 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (33/33) a 026 (0/15)
2. Llevar **7 bicis** de 086 (15/17) a 010 (0/27)
3. Llevar **8 bicis** de 260 (19/21) a 113 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2991 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
