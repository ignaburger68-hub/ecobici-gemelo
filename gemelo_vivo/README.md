# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 16:06 (hora de Ciudad de México).

## Último pronóstico: 13/12 16:06 a 17:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.0 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.99 | 14-18 |
| 112 Av. Morelos-Abraham González | 21 / 21 | 0.00 | 0.99 | 17-21 |
| 041 Reforma - Av. de la Repúblic | 25 / 25 | 0.00 | 0.98 | 20-25 |
| 029 Reforma - Bucareli | 27 / 28 | 0.00 | 0.96 | 25-28 |
| 270 De la República-Ponciano Arr | 28 / 30 | 0.00 | 0.93 | 26-30 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.84 | 22-25 |
| 555 Ribera de San Cosme - Insurg | 28 / 30 | 0.00 | 0.82 | 24-30 |
| 450 Ramos Arizpe- Av México Teno | 29 / 31 | 0.00 | 0.79 | 27-31 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.60 | 0.01 | 0-7 |
| 026 Reforma - Versalles | 10 / 12 | 0.00 | 0.50 | 7-12 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 270 (28/30) a 255 (4/33)
2. Llevar **16 bicis** de 029 (27/28) a 107-108 (25/55)
3. Llevar **7 bicis** de 260 (18/18) a 085 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1898 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
