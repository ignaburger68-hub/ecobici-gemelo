# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 20:33 (hora de Ciudad de México).

## Último pronóstico: 05/12 20:33 a 21:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.8 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 16-21 |
| 010 Reforma - Ramírez | 0 / 25 | 0.97 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.83 | 0.00 | 1-10 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.71 | 27-30 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.56 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 31 / 34 | 0.00 | 0.55 | 27-34 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.53 | 0.00 | 0-8 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.43 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.39 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 3 / 17 | 0.37 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (21/21) a 041 (1/31)
2. Llevar **12 bicis** de 029 (31/34) a 010 (0/25)
3. Llevar **7 bicis** de 117 (29/30) a 020 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1355 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
