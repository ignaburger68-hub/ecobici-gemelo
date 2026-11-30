# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 17:49 (hora de Ciudad de México).

## Último pronóstico: 30/11 17:49 a 18:49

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
| 085 Rosas Moreno - Sullivan | 0 / 14 | 1.00 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 0 / 28 | 1.00 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 26 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 15 / 20 | 0.00 | 0.96 | 17-20 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.94 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 1 / 11 | 0.93 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.89 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 2 / 18 | 0.86 | 0.00 | 0-5 |
| 116 Londres-Roma | 19 / 21 | 0.00 | 0.83 | 12-21 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.83 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (15/20) a 117 (0/28)
2. Llevar **11 bicis** de 116 (19/21) a 085 (0/14)
3. Llevar **6 bicis** de 048 (7/10) a 010 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

987 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
