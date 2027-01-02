# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 20:54 (hora de Ciudad de México).

## Último pronóstico: 01/01 20:54 a 21:54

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
| 085 Rosas Moreno - Sullivan | 11 / 11 | 0.00 | 0.99 | 8-11 |
| 450 Ramos Arizpe- Av México Teno | 27 / 27 | 0.00 | 0.99 | 25-27 |
| 260 Av. Juárez-Balderas | 13 / 14 | 0.00 | 0.85 | 12-14 |
| 010 Reforma - Ramírez | 2 / 25 | 0.54 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.52 | 13-17 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.44 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 16 / 18 | 0.00 | 0.29 | 13-18 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.27 | 6-10 |
| 012 Río Lerma - Villalongín | 10 / 12 | 0.00 | 0.23 | 8-12 |
| 270 De la República-Ponciano Arr | 5 / 30 | 0.17 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 450 (27/27) a 010 (2/25)
2. Llevar **9 bicis** de 260 (13/14) a 259 (1/26)
3. Llevar **6 bicis** de 085 (11/11) a 270 (5/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3271 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
