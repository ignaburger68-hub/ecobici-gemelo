# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 17:35 (hora de Ciudad de México).

## Último pronóstico: 30/11 17:35 a 18:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.99 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 6-10 |
| 010 Reforma - Ramírez | 0 / 26 | 0.97 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 15 / 20 | 0.00 | 0.97 | 16-20 |
| 115 Roma-Dinamarca | 3 / 22 | 0.95 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 11 | 0.90 | 0.01 | 0-3 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.85 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.05 | 0.74 | 4-14 |
| 117 Londres-Nápoles | 5 / 29 | 0.70 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (15/20) a 115 (3/22)
2. Llevar **8 bicis** de 048 (10/10) a 085 (0/14)
3. Llevar **10 bicis** de 116 (18/22) a 118 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

986 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.111 | 0.035 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.239 | 0.058 |
| Persistencia 0/1 | 0.239 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
