# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 16:51 (hora de Ciudad de México).

## Último pronóstico: 20/12 16:51 a 17:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 26-33 |
| 270 De la República-Ponciano Arr | 28 / 28 | 0.00 | 0.98 | 18-28 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.80 | 5-10 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.77 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 16 / 18 | 0.00 | 0.63 | 11-18 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.62 | 13-17 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.59 | 25-31 |
| 010 Reforma - Ramírez | 2 / 25 | 0.57 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 13 / 15 | 0.00 | 0.51 | 9-15 |
| 031 Hamburgo - Insurgentes | 30 / 35 | 0.00 | 0.44 | 26-35 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 270 (28/28) a 010 (2/25)
2. Llevar **7 bicis** de 029 (33/33) a 012 (1/12)
3. Llevar **5 bicis** de 048 (9/10) a 555 (5/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2400 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
