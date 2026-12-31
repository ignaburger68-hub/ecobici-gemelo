# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 07:46 (hora de Ciudad de México).

## Último pronóstico: 31/12 07:46 a 08:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.84** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 11 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 4 / 16 | 0.38 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 9 / 11 | 0.01 | 0.38 | 5-11 |
| 270 De la República-Ponciano Arr | 4 / 31 | 0.35 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 5 / 19 | 0.30 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 25 / 27 | 0.00 | 0.29 | 21-27 |
| 041 Reforma - Av. de la Repúblic | 5 / 27 | 0.29 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 3 / 25 | 0.24 | 0.00 | 1-9 |
| 116 Londres-Roma | 3 / 21 | 0.13 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **4 bicis** de 085 (9/11) a 048 (0/11)
2. Llevar **7 bicis** de 003 (25/27) a 114 (0/23)
3. Llevar **5 bicis** de 008 (9/14) a 086 (4/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3144 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.163 | 0.090 |
| Persistencia 0/1 | 0.163 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
