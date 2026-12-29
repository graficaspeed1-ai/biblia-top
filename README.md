# Bíblia Top

App de estudo bíblico do Jefferson: leitor em português (ARC 1911 domínio público e
Bíblia Livre CC BY 3.0 BR, via bible-api.com), busca por referência/palavra sem acento,
consulta Strong hebraico/grego (dicionários Open Scriptures, CC BY-SA) com os verbetes
mais usados resumidos em português (`data/strong-pt.json`, original em inglês recolhido
em "ver original"), favoritos e modos de estudo das skills dele (Pregação
porta-ponte-destino, Exegese, Descubra, Professor Kumon, Examinador, Saudação curta),
perspectiva arminiana/assembleiana. O botão **✦ Estudar este capítulo** fica em destaque
no leitor e a aba **Estudar** na pílula de navegação.

- Site: https://biblia-top.pages.dev (Cloudflare Pages, estático)
- APK: pasta `android/` (WebView), gerado pelo workflow Build APK
- Versão 1.2.0:
  - **Interlinear palavra a palavra** (STEPBible TAHOT/TAGNT, CC BY 4.0, Tyndale House
    Cambridge): toque no versículo → "Original palavra a palavra" (hebraico RTL/grego,
    transliteração, glosa curta em inglês, morfologia, Strong); toque na palavra abre o
    Strong em português. Dados por livro em `data/il/<LIVRO>.json`, baixados sob demanda
    e guardados no aparelho pelo service worker (offline após a primeira abertura).
  - **Referências cruzadas** (OpenBible.info/TSK, CC BY): as 12 mais votadas por
    versículo em `data/xref/<LIVRO>.json`, toque navega para a referência.
  - **Notas + destaque colorido** por versículo, persistidos e incluídos no
    exportar/importar backup JSON (com confirmação antes de apagar nota).
  - **Plano cronológico 2027 + jornada**: Bíblia inteira em ordem cronológica
    aproximada por livros, ~15 min/dia de 01/01/2027 a 31/12/2027, marcar capítulo
    lido e progresso dos 1.189 capítulos, persistido e no backup.
  - **Comentário clássico + dicionário/lugares** (`data/comentarios.json`): resumos
    próprios em português de clássicos de domínio público (Matthew Henry Concise,
    Jamieson-Fausset-Brown, Easton/Smith), filtro arminiano; introdução dos 66 livros,
    comentário dos capítulos-chave, verbetes e lugares principais — cobertura resumida,
    não de todos os capítulos.
  - Mantidos da 1.1.0: Strong em português, aba Configurações completa, toast com fila,
    indicador "Salvo neste aparelho", validação na hora, minimizar/expandir listas.
- Limitações: glosa interlinear curta em inglês (fonte STEPBible); comentário só nos
  capítulos-chave; Bíblia Livre depende de internet; plano cronológico aproximado
  por livros, sem intercalar salmos/profetas dia a dia.
