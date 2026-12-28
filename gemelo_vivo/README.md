# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 17:29 (hora de Ciudad de México).

## Último pronóstico: 28/12 17:28 a 18:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.96 | 29-33 |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.95 | 0.04 | 0-8 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.91 | 12-15 |
| 031 Hamburgo - Insurgentes | 31 / 33 | 0.00 | 0.91 | 29-33 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.85 | 25-28 |
| 260 Av. Juárez-Balderas | 16 / 19 | 0.00 | 0.83 | 15-19 |
| 555 Ribera de San Cosme - Insurg | 19 / 32 | 0.00 | 0.55 | 24-32 |
| 450 Ramos Arizpe- Av México Teno | 27 / 31 | 0.00 | 0.53 | 25-31 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.47 | 7-14 |
| 113 General Prim-Versalles | 11 / 14 | 0.01 | 0.45 | 7-14 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (32/33) a 114 (2/21)
2. Llevar **18 bicis** de 031 (31/33) a 255 (6/35)
3. Llevar **10 bicis** de 086 (13/15) a 263 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2971 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
