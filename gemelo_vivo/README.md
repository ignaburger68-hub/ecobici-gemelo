# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 08:36 (hora de Ciudad de México).

## Último pronóstico: 27/12 08:36 a 09:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.4 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.85** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 26 | 0.83 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.66 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.60 | 8-14 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.58 | 15-21 |
| 008 Reforma - General Prim | 2 / 17 | 0.53 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.52 | 5-11 |
| 555 Ribera de San Cosme - Insurg | 34 / 35 | 0.00 | 0.48 | 27-35 |
| 085 Rosas Moreno - Sullivan | 13 / 14 | 0.00 | 0.39 | 8-13 |
| 116 Londres-Roma | 4 / 23 | 0.29 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (20/21) a 010 (1/26)
2. Llevar **9 bicis** de 555 (34/35) a 114 (0/23)
3. Llevar **6 bicis** de 026 (13/14) a 256 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2862 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
