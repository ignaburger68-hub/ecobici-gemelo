# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 07:48 (hora de Ciudad de México).

## Último pronóstico: 20/12 07:48 a 08:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 003 Reforma - Insurgentes | 0 / 19 | 0.98 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.72 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 29 / 31 | 0.00 | 0.69 | 26-31 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.65 | 13-18 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.47 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 29 | 0.31 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 2 / 13 | 0.21 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 3 / 26 | 0.15 | 0.00 | 1-8 |
| 256 Gómez Farías-Sadi Carnot | 4 / 23 | 0.15 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 270 (29/31) a 114 (0/19)
2. Llevar **7 bicis** de 260 (17/18) a 086 (1/15)
3. Llevar **7 bicis** de 555 (26/32) a 020 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2362 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
