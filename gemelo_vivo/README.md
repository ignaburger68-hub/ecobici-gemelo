# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 20:04 (hora de Ciudad de México).

## Último pronóstico: 27/12 20:04 a 21:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.5 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 1 / 22 | 0.78 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.78 | 16-21 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.77 | 26-33 |
| 008 Reforma - General Prim | 1 / 15 | 0.76 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.68 | 6-10 |
| 031 Hamburgo - Insurgentes | 2 / 32 | 0.54 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 27 / 29 | 0.00 | 0.42 | 21-29 |
| 116 Londres-Roma | 20 / 23 | 0.00 | 0.31 | 17-23 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.00 | 0.28 | 9-15 |
| 085 Rosas Moreno - Sullivan | 2 / 11 | 0.28 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (32/33) a 115 (1/22)
2. Llevar **7 bicis** de 260 (20/21) a 008 (1/15)
3. Llevar **5 bicis** de 048 (9/10) a 031 (2/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2910 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
