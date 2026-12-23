# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 22:29 (hora de Ciudad de México).

## Último pronóstico: 22/12 22:29 a 23:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 15 | 1.00 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 1.00 | 13-17 |
| 115 Roma-Dinamarca | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.89 | 26-31 |
| 555 Ribera de San Cosme - Insurg | 30 / 33 | 0.00 | 0.88 | 30-33 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.84 | 17-21 |
| 116 Londres-Roma | 20 / 21 | 0.00 | 0.72 | 17-21 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.67 | 7-11 |
| 008 Reforma - General Prim | 1 / 17 | 0.36 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 30 / 34 | 0.00 | 0.35 | 29-34 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 086 (17/17) a 026 (0/15)
2. Llevar **20 bicis** de 555 (30/33) a 115 (0/24)
3. Llevar **13 bicis** de 029 (31/32) a 114 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2565 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.187 | 0.108 |
| Persistencia | 0.183 | 0.096 |
| Persistencia 0/1 | 0.183 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
