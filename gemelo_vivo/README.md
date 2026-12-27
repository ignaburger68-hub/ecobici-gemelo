# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 13:10 (hora de Ciudad de México).

## Último pronóstico: 27/12 13:09 a 14:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.98 | 6-11 |
| 026 Reforma - Versalles | 0 / 13 | 0.97 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.96 | 14-21 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.85 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 26 | 0.81 | 0.00 | 0-8 |
| 003 Reforma - Insurgentes | 1 / 26 | 0.79 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 16 | 0.68 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.66 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 2 / 34 | 0.60 | 0.00 | 0-9 |
| 029 Reforma - Bucareli | 29 / 33 | 0.00 | 0.55 | 26-33 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 260 (21/21) a 026 (0/13)
2. Llevar **7 bicis** de 048 (11/11) a 086 (1/16)
3. Llevar **13 bicis** de 029 (29/33) a 010 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2881 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
