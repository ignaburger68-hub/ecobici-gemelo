# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 16:59 (hora de Ciudad de México).

## Último pronóstico: 04/12 16:59 a 17:59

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
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 0.99 | 5-9 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.94 | 8-15 |
| 256 Gómez Farías-Sadi Carnot | 2 / 20 | 0.82 | 0.00 | 1-8 |
| 255 José Rosas Moreno-Guillermo  | 2 / 27 | 0.75 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 3 / 12 | 0.69 | 0.01 | 0-6 |
| 010 Reforma - Ramírez | 6 / 24 | 0.66 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 4 / 13 | 0.65 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 5 / 13 | 0.60 | 0.01 | 0-6 |
| 115 Roma-Dinamarca | 13 / 26 | 0.55 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (20/20) a 010 (6/24)
2. Llevar **10 bicis** de 086 (14/15) a 115 (13/26)
3. Llevar **6 bicis** de 048 (9/9) a 256 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1268 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.220 | 0.095 |
| Persistencia | 0.222 | 0.079 |
| Persistencia 0/1 | 0.222 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
