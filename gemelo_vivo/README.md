# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 18:45 (hora de Ciudad de México).

## Último pronóstico: 30/12 18:45 a 19:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.5 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 0.97 | 25-29 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.94 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 0 / 13 | 0.93 | 0.01 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.92 | 23-26 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.89 | 12-16 |
| 116 Londres-Roma | 18 / 19 | 0.00 | 0.86 | 13-19 |
| 112 Av. Morelos-Abraham González | 1 / 22 | 0.82 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 33 / 34 | 0.00 | 0.80 | 28-34 |
| 029 Reforma - Bucareli | 29 / 33 | 0.00 | 0.66 | 27-33 |
| 255 José Rosas Moreno-Guillermo  | 29 / 32 | 0.00 | 0.56 | 26-32 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 450 (29/29) a 112 (1/22)
2. Llevar **10 bicis** de 259 (25/26) a 118 (0/18)
3. Llevar **6 bicis** de 086 (15/16) a 026 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3119 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.174 | 0.107 |
| Persistencia | 0.164 | 0.089 |
| Persistencia 0/1 | 0.164 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
