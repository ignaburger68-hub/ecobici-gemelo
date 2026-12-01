# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 10:42 (hora de Ciudad de México).

## Último pronóstico: 01/12 10:42 a 11:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 1.00 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 15 / 15 | 0.00 | 0.98 | 11-15 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.98 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.98 | 17-21 |
| 555 Ribera de San Cosme - Insurg | 0 / 33 | 0.98 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 15 / 16 | 0.00 | 0.97 | 13-16 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.85 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.80 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 118 (15/16) a 085 (0/14)
2. Llevar **10 bicis** de 114 (21/21) a 086 (0/16)
3. Llevar **9 bicis** de 113 (15/15) a 555 (0/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1028 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.234 | 0.082 |
| Persistencia | 0.237 | 0.060 |
| Persistencia 0/1 | 0.237 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
