# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 08:22 (hora de Ciudad de México).

## Último pronóstico: 27/12 08:22 a 09:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.9 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.87** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.81 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.81 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 25 | 0.79 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.62 | 16-21 |
| 555 Ribera de San Cosme - Insurg | 34 / 35 | 0.00 | 0.59 | 27-35 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.49 | 6-11 |
| 085 Rosas Moreno - Sullivan | 13 / 14 | 0.00 | 0.42 | 9-14 |
| 008 Reforma - General Prim | 2 / 17 | 0.36 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.29 | 8-14 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (20/21) a 041 (2/27)
2. Llevar **12 bicis** de 555 (34/35) a 010 (1/25)
3. Llevar **4 bicis** de 048 (10/11) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2861 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
