# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 16:29 (hora de Ciudad de México).

## Último pronóstico: 27/12 16:29 a 17:29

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
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 27-33 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 15-21 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.98 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.97 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 24 / 24 | 0.00 | 0.95 | 17-24 |
| 112 Av. Morelos-Abraham González | 22 / 23 | 0.00 | 0.75 | 17-23 |
| 010 Reforma - Ramírez | 23 / 24 | 0.00 | 0.68 | 17-24 |
| 048 Independencia - Azueta | 8 / 10 | 0.05 | 0.45 | 3-10 |
| 020 Reforma- Río Támesis | 15 / 17 | 0.00 | 0.45 | 10-17 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.33 | 7-14 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 029 (33/33) a 256 (0/21)
2. Llevar **10 bicis** de 260 (21/21) a 263 (0/29)
3. Llevar **9 bicis** de 041 (24/24) a 003 (4/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2895 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
