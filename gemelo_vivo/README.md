# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 08:15 (hora de Ciudad de México).

## Último pronóstico: 13/12 08:15 a 09:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.99 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 32 / 32 | 0.00 | 0.98 | 26-32 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.63 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 32 / 33 | 0.00 | 0.63 | 26-33 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.57 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 26 | 0.54 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.50 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.46 | 21-25 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.41 | 10-15 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 270 (32/32) a 041 (0/28)
2. Llevar **13 bicis** de 555 (32/33) a 112 (0/23)
3. Llevar **7 bicis** de 113 (13/15) a 020 (2/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1865 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
