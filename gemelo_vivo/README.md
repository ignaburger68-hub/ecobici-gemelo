# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 07:05 (hora de Ciudad de México).

## Último pronóstico: 11/12 07:05 a 08:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.5 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 12 / 12 | 0.00 | 0.99 | 6-12 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.96 | 18-26 |
| 113 General Prim-Versalles | 0 / 13 | 0.95 | 0.02 | 1-9 |
| 010 Reforma - Ramírez | 23 / 25 | 0.00 | 0.70 | 16-25 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.62 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 25 / 27 | 0.00 | 0.57 | 20-27 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.57 | 7-13 |
| 041 Reforma - Av. de la Repúblic | 4 / 27 | 0.54 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 7 / 30 | 0.49 | 0.00 | 0-8 |
| 086 Sullivan-Insurgentes | 4 / 10 | 0.47 | 0.10 | 0-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 012 (12/12) a 041 (4/27)
2. Llevar **10 bicis** de 010 (23/25) a 555 (7/30)
3. Llevar **11 bicis** de 270 (25/27) a 114 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1729 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.207 | 0.096 |
| Persistencia | 0.205 | 0.087 |
| Persistencia 0/1 | 0.205 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
