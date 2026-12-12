# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 07:58 (hora de Ciudad de México).

## Último pronóstico: 12/12 07:58 a 08:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 15-17 |
| 107-108 Tolsa-Balderas | 59 / 59 | 0.00 | 0.97 | 55-59 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.76 | 7-11 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.55 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.46 | 10-15 |
| 031 Hamburgo - Insurgentes | 1 / 36 | 0.41 | 0.00 | 1-8 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.36 | 0.01 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.23 | 25-30 |
| 020 Reforma- Río Támesis | 3 / 23 | 0.18 | 0.00 | 1-8 |
| 113 General Prim-Versalles | 7 / 13 | 0.00 | 0.17 | 6-13 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 107-108 (59/59) a 114 (1/23)
2. Llevar **4 bicis** de 008 (17/17) a 086 (2/15)
3. Llevar **5 bicis** de 048 (10/11) a 031 (1/36)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1793 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
