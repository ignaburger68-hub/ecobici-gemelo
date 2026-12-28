# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 08:38 (hora de Ciudad de México).

## Último pronóstico: 28/12 08:38 a 09:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.91 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 22 | 0.89 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.71 | 11-15 |
| 450 Ramos Arizpe- Av México Teno | 4 / 29 | 0.60 | 0.00 | 0-4 |
| 116 Londres-Roma | 2 / 22 | 0.45 | 0.00 | 0-8 |
| 098 Emilio Dondé-Av. Balderas | 29 / 31 | 0.00 | 0.42 | 27-31 |
| 555 Ribera de San Cosme - Insurg | 6 / 30 | 0.40 | 0.00 | 0-8 |
| 255 José Rosas Moreno-Guillermo  | 4 / 35 | 0.40 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (13/13) a 086 (1/16)
2. Llevar **8 bicis** de 113 (12/15) a 041 (1/22)
3. Llevar **11 bicis** de 098 (29/31) a 112 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2934 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
