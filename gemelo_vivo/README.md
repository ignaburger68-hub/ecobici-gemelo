# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 06:26 (hora de Ciudad de México).

## Último pronóstico: 27/12 06:26 a 07:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.2 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-1 |
| 085 Rosas Moreno - Sullivan | 13 / 14 | 0.00 | 0.52 | 11-14 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.38 | 9-11 |
| 555 Ribera de San Cosme - Insurg | 29 / 35 | 0.00 | 0.21 | 28-35 |
| 270 De la República-Ponciano Arr | 25 / 32 | 0.00 | 0.12 | 25-31 |
| 026 Reforma - Versalles | 11 / 14 | 0.00 | 0.11 | 10-13 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.03 | 0.00 | 2-6 |
| 260 Av. Juárez-Balderas | 17 / 21 | 0.00 | 0.02 | 15-18 |
| 031 Hamburgo - Insurgentes | 5 / 36 | 0.01 | 0.00 | 3-7 |
| 086 Sullivan-Insurgentes | 8 / 16 | 0.01 | 0.00 | 4-10 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 555 (29/35) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2855 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
