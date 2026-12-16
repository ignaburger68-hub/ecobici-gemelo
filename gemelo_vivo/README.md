# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 21:13 (hora de Ciudad de México).

## Último pronóstico: 15/12 21:13 a 22:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 1.00 | 30-32 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 29-30 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 26-28 |
| 555 Ribera de San Cosme - Insurg | 31 / 33 | 0.00 | 1.00 | 32-33 |
| 041 Reforma - Av. de la Repúblic | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 19-21 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 1.00 | 27-30 |
| 112 Av. Morelos-Abraham González | 21 / 21 | 0.00 | 1.00 | 18-21 |
| 255 José Rosas Moreno-Guillermo  | 33 / 34 | 0.00 | 0.99 | 32-34 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.98 | 10-11 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (31/33) a 117 (4/30)
2. Llevar **17 bicis** de 029 (32/32) a 115 (4/25)
3. Llevar **16 bicis** de 260 (21/21) a 107-108 (28/56)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2061 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.200 | 0.102 |
| Persistencia | 0.198 | 0.092 |
| Persistencia 0/1 | 0.198 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
