# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 16:45 (hora de Ciudad de México).

## Último pronóstico: 04/12 16:45 a 17:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 24 | 1.00 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.98 | 5-9 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.96 | 16-20 |
| 255 José Rosas Moreno-Guillermo  | 1 / 27 | 0.88 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.87 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 1 / 14 | 0.79 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 3 / 11 | 0.66 | 0.02 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 3 / 20 | 0.64 | 0.00 | 1-9 |
| 555 Ribera de San Cosme - Insurg | 3 / 29 | 0.58 | 0.00 | 3-16 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 260 (19/20) a 010 (0/24)
2. Llevar **7 bicis** de 048 (9/9) a 085 (0/13)
3. Llevar **8 bicis** de 029 (29/33) a 012 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1267 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.044 |
| Sin resincronizar | 0.220 | 0.095 |
| Persistencia | 0.222 | 0.079 |
| Persistencia 0/1 | 0.222 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
