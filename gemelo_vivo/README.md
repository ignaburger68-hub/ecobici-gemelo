# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 11:55 (hora de Ciudad de México).

## Último pronóstico: 03/12 11:55 a 12:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 12-14 |
| 114 Lucerna-Abraham González | 19 / 19 | 0.00 | 0.99 | 16-19 |
| 008 Reforma - General Prim | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 8-12 |
| 107-108 Tolsa-Balderas | 8 / 8 | 0.03 | 0.99 | 4-8 |
| 010 Reforma - Ramírez | 21 / 21 | 0.00 | 0.98 | 15-21 |
| 116 Londres-Roma | 16 / 18 | 0.00 | 0.95 | 15-18 |
| 031 Hamburgo - Insurgentes | 27 / 28 | 0.00 | 0.94 | 22-28 |
| 260 Av. Juárez-Balderas | 0 / 17 | 0.91 | 0.01 | 1-11 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.00 | 0.87 | 8-13 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (16/18) a 255 (3/31)
2. Llevar **8 bicis** de 113 (14/14) a 085 (1/14)
3. Llevar **11 bicis** de 031 (27/28) a 256 (3/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1175 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.107 | 0.040 |
| Sin resincronizar | 0.230 | 0.088 |
| Persistencia | 0.235 | 0.069 |
| Persistencia 0/1 | 0.235 | 0.069 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
