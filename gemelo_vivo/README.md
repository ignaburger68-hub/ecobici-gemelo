# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 19:43 (hora de Ciudad de México).

## Último pronóstico: 01/01 19:42 a 20:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.0 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.91 | 13-16 |
| 260 Av. Juárez-Balderas | 13 / 14 | 0.00 | 0.85 | 11-14 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.70 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 10 / 11 | 0.00 | 0.68 | 8-11 |
| 041 Reforma - Av. de la Repúblic | 1 / 24 | 0.62 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 10 / 12 | 0.00 | 0.39 | 8-12 |
| 555 Ribera de San Cosme - Insurg | 6 / 33 | 0.34 | 0.00 | 0-8 |
| 450 Ramos Arizpe- Av México Teno | 24 / 27 | 0.00 | 0.21 | 19-26 |
| 008 Reforma - General Prim | 8 / 11 | 0.00 | 0.16 | 6-11 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (15/16) a 010 (0/25)
2. Llevar **9 bicis** de 260 (13/14) a 270 (1/30)
3. Llevar **6 bicis** de 085 (10/11) a 041 (1/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3266 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
