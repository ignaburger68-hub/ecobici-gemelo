# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 14:54 (hora de Ciudad de México).

## Último pronóstico: 19/12 14:54 a 15:54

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
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.98 | 9-14 |
| 107-108 Tolsa-Balderas | 0 / 59 | 0.98 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.97 | 10-15 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.97 | 13-20 |
| 031 Hamburgo - Insurgentes | 36 / 36 | 0.00 | 0.97 | 28-36 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.96 | 5-11 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.80 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.78 | 26-31 |
| 114 Lucerna-Abraham González | 19 / 20 | 0.00 | 0.78 | 16-20 |
| 010 Reforma - Ramírez | 2 / 27 | 0.72 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 031 (36/36) a 107-108 (0/59)
2. Llevar **8 bicis** de 260 (20/20) a 086 (1/16)
3. Llevar **8 bicis** de 113 (14/14) a 010 (2/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2321 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
