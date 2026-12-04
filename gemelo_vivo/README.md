# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 09:21 (hora de Ciudad de México).

## Último pronóstico: 04/12 09:21 a 10:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 1.00 | 9-11 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.81 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.77 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.77 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 22 / 26 | 0.00 | 0.75 | 22-26 |
| 555 Ribera de San Cosme - Insurg | 3 / 31 | 0.71 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.70 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 2 / 31 | 0.57 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 12 / 18 | 0.00 | 0.55 | 12-18 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 117 (22/26) a 086 (0/15)
2. Llevar **8 bicis** de 113 (11/11) a 555 (3/31)
3. Llevar **9 bicis** de 114 (12/18) a 041 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1236 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.221 | 0.092 |
| Persistencia | 0.224 | 0.076 |
| Persistencia 0/1 | 0.224 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
