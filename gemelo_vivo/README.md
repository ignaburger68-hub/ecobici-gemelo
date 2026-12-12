# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 17:47 (hora de Ciudad de México).

## Último pronóstico: 12/12 17:47 a 18:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.2 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 25 | 0.98 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.96 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.90 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.85 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 2 / 31 | 0.82 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.80 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.79 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 4 / 22 | 0.78 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 10 | 0.06 | 0.60 | 2-9 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.52 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 107-108 (43/59) a 041 (1/29)
2. Llevar **14 bicis** de 107-108 (43/59) a 115 (0/25)
3. Llevar **12 bicis** de 098 (24/30) a 112 (4/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1834 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
