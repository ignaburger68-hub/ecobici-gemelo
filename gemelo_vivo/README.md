# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 07:25 (hora de Ciudad de México).

## Último pronóstico: 27/12 07:25 a 08:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.0 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 13 / 14 | 0.00 | 0.64 | 11-14 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.62 | 8-11 |
| 555 Ribera de San Cosme - Insurg | 33 / 35 | 0.00 | 0.62 | 31-35 |
| 026 Reforma - Versalles | 11 / 14 | 0.00 | 0.25 | 10-14 |
| 260 Av. Juárez-Balderas | 18 / 21 | 0.00 | 0.12 | 16-21 |
| 270 De la República-Ponciano Arr | 26 / 32 | 0.00 | 0.09 | 25-31 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 27 | 0.00 | 0.06 | 23-26 |
| 256 Gómez Farías-Sadi Carnot | 4 / 23 | 0.04 | 0.00 | 2-6 |
| 098 Emilio Dondé-Av. Balderas | 28 / 31 | 0.00 | 0.01 | 26-29 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 555 (33/35) a 114 (0/23)
2. Llevar **6 bicis** de 085 (13/14) a 256 (4/23)
3. Llevar **5 bicis** de 048 (10/11) a 041 (5/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2857 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
