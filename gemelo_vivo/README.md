# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 17:43 (hora de Ciudad de México).

## Último pronóstico: 28/12 17:43 a 18:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 30-33 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 1.00 | 12-15 |
| 555 Ribera de San Cosme - Insurg | 30 / 33 | 0.00 | 0.98 | 32-33 |
| 031 Hamburgo - Insurgentes | 32 / 33 | 0.00 | 0.98 | 29-33 |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.95 | 0.03 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.94 | 25-28 |
| 026 Reforma - Versalles | 11 / 12 | 0.00 | 0.89 | 7-12 |
| 260 Av. Juárez-Balderas | 15 / 19 | 0.00 | 0.85 | 16-19 |
| 116 Londres-Roma | 19 / 22 | 0.00 | 0.63 | 16-22 |
| 048 Independencia - Azueta | 1 / 9 | 0.46 | 0.17 | 1-9 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (30/33) a 263 (2/29)
2. Llevar **15 bicis** de 031 (32/33) a 114 (3/23)
3. Llevar **12 bicis** de 086 (15/15) a 255 (6/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2972 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.169 | 0.090 |
| Persistencia 0/1 | 0.169 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
