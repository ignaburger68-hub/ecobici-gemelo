# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 16:10 (hora de Ciudad de México).

## Último pronóstico: 30/11 16:10 a 17:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 0 / 31 | 0.99 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.01 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.94 | 0.00 | 0-8 |
| 026 Reforma - Versalles | 1 / 12 | 0.88 | 0.01 | 0-5 |
| 117 Londres-Nápoles | 4 / 29 | 0.87 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 3 / 19 | 0.86 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 19 / 21 | 0.00 | 0.74 | 16-21 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (19/21) a 117 (4/29)
2. Llevar **10 bicis** de 119 (17/25) a 010 (0/26)
3. Llevar **9 bicis** de 116 (17/23) a 118 (3/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

980 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.239 | 0.058 |
| Persistencia 0/1 | 0.239 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
