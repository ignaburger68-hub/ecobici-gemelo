# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 19:22 (hora de Ciudad de México).

## Último pronóstico: 05/12 19:22 a 20:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.97 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 0 / 21 | 0.93 | 0.00 | 0-10 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.93 | 15-20 |
| 115 Roma-Dinamarca | 0 / 24 | 0.91 | 0.00 | 1-11 |
| 048 Independencia - Azueta | 10 / 11 | 0.01 | 0.78 | 5-11 |
| 116 Londres-Roma | 1 / 17 | 0.76 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 2 / 26 | 0.54 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 2 / 31 | 0.43 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (19/20) a 010 (0/25)
2. Llevar **6 bicis** de 048 (10/11) a 086 (0/16)
3. Llevar **11 bicis** de 029 (27/33) a 256 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1350 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
