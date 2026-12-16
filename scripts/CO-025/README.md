# Scripts — CO-025

Scripts futuros para inventariar os sete shards, fixar revisão/checksums, inspeccionar esquemas Parquet, auditar metadados e direitos, validar OCR, classificar idioma/variante histórica, deduplicar obras/edições e produzir relatórios de qualidade.

Não iniciar processamento em massa antes de confirmar a revisão, o esquema físico de todos os Parquet e a política de direitos por item. Preservar originais em `data/CO-025/source/` e derivados em `data/CO-025/output/`.

Os relatórios devem discriminar documentos e palavras por língua/variante, período, fonte de digitalização, qualidade OCR e motivo de rejeição. Manter PT-PT histórico separado de PT-PT contemporâneo e PT-BR; preservar identificadores e grafia original.