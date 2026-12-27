# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 07:54 (hora de Ciudad de México).

## Último pronóstico: 27/12 07:54 a 08:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.9 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.78** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 34 / 35 | 0.00 | 0.69 | 30-35 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.60 | 7-11 |
| 085 Rosas Moreno - Sullivan | 13 / 14 | 0.00 | 0.53 | 11-14 |
| 026 Reforma - Versalles | 11 / 14 | 0.00 | 0.18 | 9-13 |
| 260 Av. Juárez-Balderas | 18 / 21 | 0.00 | 0.17 | 15-20 |
| 256 Gómez Farías-Sadi Carnot | 3 / 22 | 0.17 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 5 / 27 | 0.09 | 0.00 | 1-8 |
| 116 Londres-Roma | 4 / 23 | 0.07 | 0.00 | 1-7 |
| 270 De la República-Ponciano Arr | 25 / 32 | 0.00 | 0.03 | 23-29 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 555 (34/35) a 114 (0/23)
2. Llevar **4 bicis** de 048 (10/11) a 256 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2859 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
