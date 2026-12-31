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
- Versão 1.4.1: Oitavo estudo pronto: 36 nomes de Deus (nome, ocasião, significado e oração por cada nome).
- Versão 1.4.0:
  - **Púlpito** (aba própria na pílula): mensagens em tópicos na estrutura
    porta · ponte · destino (título, texto base, tipo expositiva/textual/
    temática, meta de minutos; cada tópico com observação, aplicação,
    ilustração, frase-chave e versículo; subir/descer/apagar tópico com
    confirmação, salvamento automático local). Importar estudo pronto ou
    salvo virando tópicos editáveis (títulos do estudo viram tópicos,
    introdução=porta, conclusão=destino). **Modo pregar**: tela cheia,
    fonte grande ajustável, tela acesa (wake lock), cronômetro com meta,
    barra de progresso, aviso faltando 5 min e ao cumprir a meta
    (vibração), navegar tópicos por botão, seta ou deslize. **Slides**
    dos tópicos (um por vez, toque/seta/deslize), baixar slides em HTML
    avulso e imprimir/salvar PDF. **Agenda de pregações** local
    (data/hora/local/tema, mensagem ligada opcional, editar/apagar com
    confirmação; pré-cadastrado só Next e Deep 09/01/2027 19h, tema e
    local em branco editáveis). Tudo em `localStorage` (`bt:pulpit`) e
    incluído no exportar/importar backup JSON.
- Versão 1.3.6:
  - Sétimo estudo pronto: a Igreja dividida antes de Lutero — 366
    (Dâmaso/Ursino, 137 mortos), 1054, 1204, 1409 três pretendentes;
    Ef 4:3-6, posição católica com justiça, sem triunfalismo.
- Versão 1.3.5:
  - Sexto estudo pronto: o desvio do Êxodo — por que Deus não guiou Israel
    pelo caminho da costa (~300 km, Êx 13:17-18), coluna, Mar Vermelho
    (lugar debatido), Mara/Elim, Sinai e 40 anos por incredulidade (Nm 14).
- Versão 1.3.4:
  - Quinto estudo pronto: geografia de Jesus — Belém, Nazaré, Jordão,
    Cafarnaum, Cesareia de Filipe e Jerusalém numa faixa de menos de 200 km
    (distâncias aproximadas; mapa ilustra, texto manda).
- Versão 1.3.3:
  - Quarto estudo pronto: dois julgamentos — Tribunal de Cristo (bēma,
    2 Co 5:10) e Grande Trono Branco (Ap 20:11-15), em `data/estudos.json`.
- Versão 1.3.2:
  - Terceiro estudo pronto: Efésios 5:18-21, enchei-vos do Espírito
    (plērousthe, plenitude contínua), em `data/estudos.json`.
- Versão 1.3.1:
  - **Estudos prontos** (`data/estudos.json`): cartão na aba Estudar com estudos
    completos do Jefferson (Efésios 1:3-14 identidade em Cristo; tatuagem,
    Levítico 19:28 no contexto), abrindo no visual de estudo com
    Salvar/Copiar/Baixar/Ouvir. Comentário de Efésios 1 em `data/comentarios.json`.
- Versão 1.3.0:
  - **Atlas — resumo visual dos 66 livros** (`data/atlas.json`): aba própria na pílula,
    tema em uma frase, autor/data aproximada, linha do tempo início-meio-fim,
    personagens principais, versículo-chave, fio condutor e posição na ordem
    cronológica. Busca sem acento, filtro AT/NT/favoritos, ordem canônica ou
    cronológica, toque abre o livro no leitor, copiar/compartilhar resumo, favoritar
    livro (no backup). Conteúdo próprio em português, perspectiva
    arminiana/assembleiana, a partir de clássicos de domínio público — sem copiar
    material pago. Datas de autoria aproximadas e debatidas.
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
