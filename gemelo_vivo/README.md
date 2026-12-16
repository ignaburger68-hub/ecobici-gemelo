# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 21:27 (hora de Ciudad de México).

## Último pronóstico: 15/12 21:27 a 22:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 1.00 | 26-29 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 1.00 | 28-32 |
| 255 José Rosas Moreno-Guillermo  | 33 / 33 | 0.00 | 1.00 | 31-33 |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 1.00 | 30-33 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 1.00 | 17-20 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 1.00 | 8-11 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 1.00 | 27-29 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.99 | 28-30 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 8-14 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.98 | 9-13 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (32/33) a 117 (3/30)
2. Llevar **15 bicis** de 260 (19/20) a 118 (0/18)
3. Llevar **18 bicis** de 450 (28/29) a 031 (2/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2062 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.200 | 0.102 |
| Persistencia | 0.198 | 0.092 |
| Persistencia 0/1 | 0.198 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
