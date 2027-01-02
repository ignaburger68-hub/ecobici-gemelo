# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/01/2027 09:28 (hora de Ciudad de México).

## Último pronóstico: 02/01 09:28 a 10:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.7 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.99 | 13-18 |
| 260 Av. Juárez-Balderas | 0 / 15 | 0.97 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 1 / 26 | 0.73 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 24 | 0.68 | 0.00 | 1-10 |
| 012 Río Lerma - Villalongín | 9 / 10 | 0.00 | 0.65 | 6-10 |
| 116 Londres-Roma | 20 / 22 | 0.00 | 0.60 | 17-22 |
| 010 Reforma - Ramírez | 1 / 23 | 0.60 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 9 / 11 | 0.00 | 0.55 | 6-11 |
| 085 Rosas Moreno - Sullivan | 10 / 11 | 0.00 | 0.51 | 7-11 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.31 | 8-13 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 020 (18/18) a 041 (1/24)
2. Llevar **6 bicis** de 116 (20/22) a 260 (0/15)
3. Llevar **5 bicis** de 026 (9/11) a 119 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3294 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.172 | 0.106 |
| Persistencia | 0.159 | 0.087 |
| Persistencia 0/1 | 0.159 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
