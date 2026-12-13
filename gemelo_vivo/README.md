# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 16:21 (hora de Ciudad de México).

## Último pronóstico: 13/12 16:21 a 17:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.0 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.99 | 24-28 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.99 | 25-31 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.88 | 14-18 |
| 112 Av. Morelos-Abraham González | 21 / 22 | 0.00 | 0.87 | 18-22 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.81 | 22-25 |
| 026 Reforma - Versalles | 11 / 12 | 0.00 | 0.74 | 8-12 |
| 450 Ramos Arizpe- Av México Teno | 29 / 31 | 0.00 | 0.69 | 25-31 |
| 048 Independencia - Azueta | 6 / 8 | 0.04 | 0.63 | 3-8 |
| 555 Ribera de San Cosme - Insurg | 27 / 30 | 0.00 | 0.63 | 23-30 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.62 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 270 (31/31) a 255 (6/33)
2. Llevar **8 bicis** de 029 (28/28) a 085 (1/14)
3. Llevar **10 bicis** de 260 (17/18) a 003 (5/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1899 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
