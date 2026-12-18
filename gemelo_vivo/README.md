# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 10:07 (hora de Ciudad de México).

## Último pronóstico: 18/12 10:07 a 11:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.5 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 1.00 | 9-13 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 1.00 | 18-22 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.87 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.79 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.76 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.71 | 24-30 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.67 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.56 | 4-11 |
| 555 Ribera de San Cosme - Insurg | 3 / 33 | 0.49 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 114 (22/22) a 086 (0/16)
2. Llevar **10 bicis** de 113 (13/13) a 256 (1/23)
3. Llevar **12 bicis** de 098 (29/30) a 041 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2229 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.194 | 0.106 |
| Persistencia | 0.191 | 0.096 |
| Persistencia 0/1 | 0.191 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
