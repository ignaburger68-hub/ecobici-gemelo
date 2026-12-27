# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 16:15 (hora de Ciudad de México).

## Último pronóstico: 27/12 16:15 a 17:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 15-21 |
| 048 Independencia - Azueta | 10 / 10 | 0.02 | 0.97 | 4-10 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.83 | 27-33 |
| 003 Reforma - Insurgentes | 1 / 27 | 0.78 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 22 / 23 | 0.00 | 0.75 | 18-23 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.73 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 24 / 25 | 0.00 | 0.71 | 19-25 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.55 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 15 / 17 | 0.00 | 0.45 | 11-17 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (32/33) a 003 (1/27)
2. Llevar **10 bicis** de 260 (21/21) a 256 (1/21)
3. Llevar **10 bicis** de 112 (22/23) a 263 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2894 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
