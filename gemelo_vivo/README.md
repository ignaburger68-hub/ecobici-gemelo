# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 20:40 (hora de Ciudad de México).

## Último pronóstico: 01/01 20:39 a 21:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 27 / 27 | 0.00 | 0.99 | 25-27 |
| 085 Rosas Moreno - Sullivan | 11 / 11 | 0.00 | 0.99 | 7-11 |
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 13 / 14 | 0.00 | 0.71 | 10-14 |
| 086 Sullivan-Insurgentes | 14 / 16 | 0.00 | 0.65 | 12-16 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.60 | 6-10 |
| 020 Reforma- Río Támesis | 17 / 18 | 0.00 | 0.59 | 14-18 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.39 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 10 / 12 | 0.00 | 0.23 | 7-12 |
| 270 De la República-Ponciano Arr | 4 / 30 | 0.19 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 450 (27/27) a 010 (0/25)
2. Llevar **7 bicis** de 260 (13/14) a 259 (2/26)
3. Llevar **8 bicis** de 086 (14/16) a 270 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3270 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.172 | 0.106 |
| Persistencia | 0.159 | 0.087 |
| Persistencia 0/1 | 0.159 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
