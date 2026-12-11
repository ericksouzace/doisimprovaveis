# Dois Improváveis — base editorial para Lovable

**Material privado.** Contém conversas e fotos pessoais sem revisão integral de privacidade. Use apenas com autorização de ambos. Mantenha o repositório privado, autorize o Lovable somente para o projeto necessário e não publique o arquivo bruto, índices completos ou fotos não selecionadas. Um repositório privado não torna automaticamente o site publicado privado.

## Como usar
1. Crie um projeto no Lovable, conecte GitHub em More → Developer → Git e use o repositório privado criado pelo Lovable.
2. Extraia este ZIP e adicione as pastas `referencias_privadas/` e `briefing/` à raiz desse repositório, sem substituir o código inicial. Use Git/GitHub Desktop (não envie o ZIP fechado).
3. No Lovable, instrua o agente a ler e executar integralmente `briefing/PROMPT_LOVABLE.md`. O arquivo já contém o prompt mestre, 45 cenas propostas, direção de arte, som, interações, arquitetura, regras editoriais e testes. O agente deve informar quais arquivos conseguiu acessar e trabalhar em etapas.
4. Não mova o acervo bruto para `public/`, `dist/` ou código enviado ao navegador. Copie exclusivamente as mídias selecionadas e autorizadas para a implementação. Antes de publicar, revise o build e as configurações de acesso. Remova os arquivos privados da versão de produção; não confie apenas em ocultar links.

## Conteúdo
- 46.035 registros datados, incluindo eventos do sistema, em 39 dias com registros (01/11 a 10/12/2026).
- 550 fotos originais, organizadas por data e com índice de associação ao histórico.
- Guia editorial anterior, sujeito a verificação dos IDs de mensagem e às correções posteriores.
- Referência visual do HTML original e versão corrigida, apenas para comparação, não como código a reaproveitar.
- Não contém os áudios e vídeos omitidos pela exportação original; a V3 acrescenta 12 vídeos de uma exportação complementar, sem correspondência confirmada com os marcadores de omissão. Não invente esses arquivos.

## Base expandida — auditoria 11/12/2026

- `referencias_privadas/04_Contexto/mensagens.jsonl`: todos os 46.035 registros, com ID estável, autoria, data, horário, sessão e temas indicativos por regras lexicais. Não confundir correspondência de palavras com interpretação semântica.
- `sessoes.json`: 351 sessões de conversa delimitadas por intervalo de 30 minutos ou mudança de dia, com temas e fotos.
- `fotos_com_contexto.json`: 550 fotos originais verificadas por SHA-256 e decodificação, associadas ao registro exato de envio, até 12 falas anteriores e 12 posteriores da mesma sessão, categorias visuais preliminares e indicação de privacidade.
- `catalogo_visual.csv` e `Pranchas/`: triagem visual das 550 miniaturas em 11 pranchas; a classificação é aproximada e não substitui inspeção em resolução integral, especialmente prints e documentos.
- `temas_ids.json`, `dias_tematicos.json`, `candidatos_editoriais.json`: trilhas de pesquisa para o agente consultar o acervo completo.
- `auditoria.json`: contagens, metodologia e limitações.
- `briefing/ROTEIRO_VALIDADO.md` e `.json`: 25 etapas candidatas com referências extraídas do texto original. Priorize este roteiro em relação ao guia anterior, use os demais arquivos para ampliar sem inventar.

ATENÇÃO: o acervo inclui imagens de identificação, documentos, capturas financeiras e terceiros. Nunca copie toda a pasta privada para a publicação. Autorização de Larissa e dos terceiros quando aplicável deve ser verificada. As sinalizações automáticas e por miniatura são incompletas; confira cada item selecionado.

## ACERVO COMPLEMENTAR V3 — VÍDEOS ORIGINAIS

O acervo contém 12 MP4 adicionais em `referencias_privadas/05_Videos/Originais/`, acompanhados por `catalogo_videos.json`, `Prancha_visual.jpg`, `Previa/`, `envios_originais.txt` e `auditoria_videos.json` nessa mesma pasta. Consulte o catálogo antes de selecionar mídias. Os vídeos foram encaminhados no mesmo horário em 11/12/2026; isso não estabelece a data de gravação nem o contexto original. Não invente correspondências com mensagens do casal. A triagem foi feita com três quadros por vídeo e metadados; revise integralmente imagem e áudio antes de publicar.

Use vídeos como memórias vivas, não como enfeites aleatórios. Priorize gestos de coração e carinho nas cenas do coração e da rotina, retratos em montagens íntimas, paisagens nas cenas de céus compartilhados. O vídeo de instrumentos só poderá entrar após revisão de conteúdo, consentimento de terceiros e direitos do áudio. Preserve o aspecto original (11 verticais e 1 horizontal), sem cortar rostos, sem deformar e sem reconstruir detalhes. Não atribua local, data, autoria ou fala sem evidência.

Implemente um componente MemoryVideo com poster local, playsInline, controles acessíveis, preload=metadata ou none, reprodução por toque, pausa ao sair do capítulo, fallback e controle central de áudio. Não carregue os 12 vídeos na capa; não reproduza simultaneamente; mantenha o som desligado até ação explícita e pause/atenuar a trilha enquanto um áudio original autorizado estiver tocando. Sem autoplay obrigatório, sem bloquear o botão Continuar. Se o vídeo falhar, mostrar poster e texto sem prejudicar navegação. Use apenas cópias selecionadas e autorizadas no frontend; originais e índices ficam privados. Não confunda estes clipes com o curta-metragem Dois Improváveis, que continua condicionado à disponibilidade.
