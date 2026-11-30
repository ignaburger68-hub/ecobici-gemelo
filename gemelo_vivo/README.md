# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 17:07 (hora de Ciudad de México).

## Último pronóstico: 30/11 17:07 a 18:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 0 / 29 | 1.00 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 1-10 |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.94 | 0.00 | 0-7 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.92 | 18-22 |
| 026 Reforma - Versalles | 1 / 11 | 0.92 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.84 | 0.00 | 0-8 |
| 010 Reforma - Ramírez | 4 / 26 | 0.82 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 8 / 19 | 0.00 | 0.79 | 16-19 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.74 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 2 / 29 | 0.67 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 116 (21/22) a 117 (0/29)
2. Llevar **7 bicis** de 260 (8/19) a 010 (4/26)
3. Llevar **7 bicis** de 086 (12/16) a 041 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

984 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.239 | 0.057 |
| Persistencia 0/1 | 0.239 | 0.057 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
