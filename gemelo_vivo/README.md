# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 20:22 (hora de Ciudad de México).

## Último pronóstico: 09/12 20:22 a 21:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 29-33 |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 23 | 0.98 | 0.00 | 0-8 |
| 116 Londres-Roma | 0 / 21 | 0.94 | 0.00 | 1-10 |
| 029 Reforma - Bucareli | 32 / 34 | 0.00 | 0.86 | 30-34 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.80 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 7 / 10 | 0.01 | 0.67 | 6-10 |
| 086 Sullivan-Insurgentes | 6 / 13 | 0.05 | 0.44 | 4-13 |
| 260 Av. Juárez-Balderas | 10 / 18 | 0.00 | 0.39 | 9-18 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.38 | 0.01 | 0-8 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (33/33) a 115 (0/23)
2. Llevar **11 bicis** de 029 (32/34) a 116 (0/21)
3. Llevar **10 bicis** de 270 (15/27) a 020 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1642 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.083 |
| Persistencia 0/1 | 0.212 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
