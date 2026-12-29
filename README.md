# Bíblia Top

App de estudo bíblico do Jefferson: leitor em português (ARC 1911 domínio público e
Bíblia Livre CC BY 3.0 BR, via bible-api.com), busca por referência/palavra sem acento,
consulta Strong hebraico/grego (dicionários Open Scriptures, CC BY-SA) com os verbetes
mais usados resumidos em português (`data/strong-pt.json`, original em inglês recolhido
em "ver original"), favoritos e modos de estudo das skills dele (Pregação
porta-ponte-destino, Exegese, Descubra, Professor Kumon, Examinador, Saudação curta),
perspectiva arminiana/assembleiana.

- Site: https://biblia-top.pages.dev (Cloudflare Pages, estático)
- APK: pasta `android/` (WebView), gerado pelo workflow Build APK
- Versão 1.1.0: Strong em português nos códigos mais usados, aba Configurações
  (tradução padrão, fonte, tema claro/escuro/auto, números de versículo, idioma do
  Strong, velocidade/voz da leitura, tela acesa, exportar/importar backup JSON,
  limpar cache, apagar dados locais, créditos), toast com fila, indicador
  "Salvo neste aparelho", validação na hora e minimizar/expandir listas.
- Limitação: sem interlinear palavra a palavra; Strong por código/transliteração.
  Verbetes fora da cobertura em português mostram o original em inglês.
