# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 18:03 (hora de Ciudad de México).

## Último pronóstico: 01/01 18:03 a 19:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 22 | 0.98 | 0.00 | 1-7 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.97 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 1 / 29 | 0.81 | 0.00 | 1-8 |
| 026 Reforma - Versalles | 1 / 11 | 0.80 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 25 | 0.50 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 13 / 17 | 0.00 | 0.24 | 10-16 |
| 085 Rosas Moreno - Sullivan | 3 / 11 | 0.24 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 6 / 13 | 0.01 | 0.17 | 5-13 |
| 010 Reforma - Ramírez | 4 / 25 | 0.17 | 0.00 | 1-7 |
| 008 Reforma - General Prim | 4 / 11 | 0.15 | 0.01 | 1-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 086 (13/17) a 041 (0/22)
2. Llevar **10 bicis** de 450 (19/27) a 270 (1/29)
3. Llevar **5 bicis** de 003 (18/29) a 026 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3259 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.172 | 0.106 |
| Persistencia | 0.160 | 0.087 |
| Persistencia 0/1 | 0.160 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
