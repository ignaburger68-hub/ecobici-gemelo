# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 06:44 (hora de Ciudad de México).

## Último pronóstico: 28/12 06:44 a 07:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 1.00 | 0.00 | 0-3 |
| 116 Londres-Roma | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.74 | 0.00 | 0-2 |
| 112 Av. Morelos-Abraham González | 21 / 23 | 0.00 | 0.46 | 19-23 |
| 026 Reforma - Versalles | 10 / 13 | 0.00 | 0.42 | 9-13 |
| 010 Reforma - Ramírez | 1 / 24 | 0.38 | 0.00 | 1-10 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.24 | 26-31 |
| 256 Gómez Farías-Sadi Carnot | 5 / 21 | 0.21 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.19 | 5-10 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 026 (10/13) a 085 (0/10)
2. Llevar **7 bicis** de 112 (21/23) a 008 (0/16)
3. Llevar **4 bicis** de 012 (9/13) a 116 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2926 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
