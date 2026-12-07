# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 18:52 (hora de Ciudad de México).

## Último pronóstico: 06/12 18:52 a 19:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 0 / 32 | 0.98 | 0.00 | 2-12 |
| 029 Reforma - Bucareli | 29 / 30 | 0.00 | 0.88 | 21-30 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.81 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.74 | 11-15 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.73 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.71 | 0.00 | 0-9 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.68 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 26 | 0.60 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 3 / 25 | 0.46 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 2 / 11 | 0.46 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (29/30) a 031 (0/32)
2. Llevar **9 bicis** de 113 (14/15) a 003 (1/29)
3. Llevar **8 bicis** de 041 (17/28) a 112 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1420 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
