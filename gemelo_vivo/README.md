# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 06:49 (hora de Ciudad de México).

## Último pronóstico: 13/12 06:49 a 07:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.5 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.96 | 26-33 |
| 010 Reforma - Ramírez | 0 / 25 | 0.96 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.82 | 28-32 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.75 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.67 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.40 | 21-25 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.33 | 11-15 |
| 020 Reforma- Río Támesis | 4 / 20 | 0.11 | 0.00 | 1-5 |
| 085 Rosas Moreno - Sullivan | 4 / 14 | 0.11 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 555 (33/33) a 086 (2/15)
2. Llevar **12 bicis** de 270 (31/32) a 112 (0/23)
3. Llevar **10 bicis** de 259 (24/25) a 041 (1/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1859 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
