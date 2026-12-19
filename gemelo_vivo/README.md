# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 15:08 (hora de Ciudad de México).

## Último pronóstico: 19/12 15:08 a 16:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.99 | 17-21 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.97 | 6-11 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 11-15 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.97 | 10-15 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.97 | 0.01 | 0-7 |
| 119 Turín-Abraham González | 27 / 28 | 0.00 | 0.87 | 23-28 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.76 | 26-31 |
| 555 Ribera de San Cosme - Insurg | 34 / 35 | 0.00 | 0.76 | 26-35 |
| 107-108 Tolsa-Balderas | 1 / 59 | 0.76 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.76 | 14-20 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 119 (27/28) a 086 (0/14)
2. Llevar **11 bicis** de 114 (21/21) a 107-108 (1/59)
3. Llevar **13 bicis** de 555 (34/35) a 112 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2322 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
