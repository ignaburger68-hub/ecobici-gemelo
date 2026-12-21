# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 18:03 (hora de Ciudad de México).

## Último pronóstico: 20/12 18:03 a 19:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 28-33 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.98 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.82 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.78 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 9 / 10 | 0.02 | 0.71 | 4-10 |
| 555 Ribera de San Cosme - Insurg | 3 / 31 | 0.55 | 0.00 | 0-10 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.49 | 24-31 |
| 260 Av. Juárez-Balderas | 16 / 18 | 0.00 | 0.46 | 11-18 |
| 255 José Rosas Moreno-Guillermo  | 3 / 31 | 0.25 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 12 / 16 | 0.00 | 0.24 | 10-16 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 029 (33/33) a 086 (0/13)
2. Llevar **14 bicis** de 117 (29/31) a 555 (3/31)
3. Llevar **4 bicis** de 048 (9/10) a 085 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2405 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
