# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 06:34 (hora de Ciudad de México).

## Último pronóstico: 13/12 06:34 a 07:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.5 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 25 | 0.97 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.87 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 30 / 32 | 0.00 | 0.79 | 29-32 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.65 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 31 / 33 | 0.00 | 0.63 | 26-33 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.35 | 11-15 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 25 | 0.00 | 0.17 | 21-25 |
| 085 Rosas Moreno - Sullivan | 4 / 14 | 0.11 | 0.00 | 1-6 |
| 116 Londres-Roma | 18 / 21 | 0.00 | 0.07 | 14-19 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 270 (30/32) a 086 (2/15)
2. Llevar **11 bicis** de 555 (31/33) a 112 (0/23)
3. Llevar **6 bicis** de 113 (13/15) a 041 (1/28)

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
