# Resultados de la ejecución

Proveedor: gemini · Modelo: gemini-3.8-flash

## Experimento: prompt básico vs. optimizado (promedios sobre 3 temas)

| variante | palabras | largo_ok | cta_whatsapp | marcas_pt_br | numeros_inventados | variante_portugues | fidelidad_ficha | tono_marca |
|---|---|---|---|---|---|---|---|---|
| básico | 286.0 | 0.0 | 0.0 | 2 | 2 | 1.67 | 2.33 | 1.67 |
| optimizado | 93.0 | 1.0 | 1.0 | 0 | 0 | 5.0 | 5.0 | 5.0 |

## Pipeline: controles y rúbrica por pieza

| pieza | palabras | largo_ok | marcas_pt_br | numeros_fuera_de_ficha | cta_whatsapp | variante_portugues | fidelidad_ficha | tono_marca |
|---|---|---|---|---|---|---|---|---|
| artículo 1 | 515 | True | [] | [] | True | 5 | 5 | 5 |
| instagram 1 | 96 | True | [] | [] | True | 5 | 5 | 5 |
| artículo 2 | 504 | True | [] | [] | True | 5 | 5 | 5 |
| instagram 2 | 88 | True | [] | [] | True | 5 | 5 | 5 |
| artículo 3 | 509 | True | [] | [] | True | 4 | 5 | 5 |
| instagram 3 | 95 | True | [] | [] | True | 5 | 5 | 5 |

## Uso

Llamadas: 14 · tokens de entrada: 19664 · tokens de salida: 33274 · costo estimado: USD 0.0000
