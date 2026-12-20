# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 17:49 (hora de Ciudad de México).

## Último pronóstico: 20/12 17:49 a 18:49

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
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 28-33 |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.98 | 5-10 |
| 012 Río Lerma - Villalongín | 1 / 10 | 0.70 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.64 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 13 | 0.52 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.51 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 16 / 18 | 0.00 | 0.49 | 11-18 |
| 117 Londres-Nápoles | 28 / 31 | 0.00 | 0.40 | 24-31 |
| 555 Ribera de San Cosme - Insurg | 4 / 32 | 0.37 | 0.00 | 1-10 |
| 118 Liverpool-Dinamarca | 13 / 16 | 0.00 | 0.32 | 11-16 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (33/33) a 555 (4/32)
2. Llevar **5 bicis** de 048 (10/10) a 086 (2/13)
3. Llevar **4 bicis** de 260 (16/18) a 012 (1/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2404 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
