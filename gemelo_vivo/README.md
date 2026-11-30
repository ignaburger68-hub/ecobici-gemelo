# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 16:53 (hora de Ciudad de México).

## Último pronóstico: 30/11 16:53 a 17:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 26 | 1.00 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 0 / 11 | 0.99 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 1 / 28 | 0.98 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.89 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.81 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 3 / 15 | 0.79 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 24 | 0.76 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 3 / 33 | 0.74 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.01 | 0.71 | 6-15 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 107-108 (41/58) a 117 (1/28)
2. Llevar **14 bicis** de 116 (18/22) a 010 (0/26)
3. Llevar **8 bicis** de 086 (12/15) a 041 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

983 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.239 | 0.058 |
| Persistencia 0/1 | 0.239 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
