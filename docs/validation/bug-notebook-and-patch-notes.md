# Caderno de bugs e notas de correção

Última atualização: 2026-12-21  
Branch: feature/mobile-landscape-controls-redesign  
PR: #2 (em correção; publicação condicionada à verificação automatizada e confirmação do deploy).

## Critério de evidência
- **Verificado estaticamente:** conteúdo, seletores, regras ou sintaxe examinados no código.
- **Teste de navegador/dispositivo:** só marcar após execução real no navegador ou aparelho.
- **Não validado:** não declarar como pronto.

## Correções registradas

### 2026-12-21 — Reconstrução da criação de personagem
- Substituída a estrutura anterior por composição de três áreas e oito etapas.
- Opções de rosto, cabelo, barba, pele, olhos, apresentação, proporções, marcas e aparência de equipamento ligadas à prévia.
- Nome vazio por padrão; sobrenome opcional.
- Seleção de perícias limitada à quantidade definida para cada classe.
- Mantida a separação entre classe e guilda.
- **Verificado estaticamente:** JavaScript analisado por compilação V8, presença dos doze IDs de classe, nome vazio, etapas, prévia e validação de quantidade de perícias.
- **Não validado:** fidelidade artística, responsividade real, acessibilidade, execução no Android, salvamento e integração de rede.

### 2026-12-21 — Barba padrão
- Corrigido o estado inicial em que o preset de barba selecionado escondia a barba.
- O preset inicial agora mostra barba; a quinta opção representa ausência de barba.
- **Verificado estaticamente:** JavaScript continua analisável após a correção.
- **Não validado:** resultado visual em navegador/dispositivo.

## Bugs e limitações em aberto
| ID | Prioridade | Problema | Próxima ação |
|---|---|---|---|
| VIS-001 | Crítica | Personagem SVG não alcança o realismo pictórico da referência principal. | Produzir arte original de corpo inteiro coerente com a referência e integrar estados de aparência. |
| VIS-002 | Alta | Presets de rosto/cabelo/barba usam miniaturas genéricas repetidas. | Criar miniaturas distintas sincronizadas com a prévia. |
| VIS-003 | Alta | Cenário SVG é geométrico, não a fortaleza pictórica da referência. | Substituir por fundo ilustrado otimizado. |
| VIS-004 | Alta | Só Humano/Soldado provisórios. | Integrar catálogos oficiais de raça/origem antes de habilitar mecânicas. |
| MEC-001 | Alta | Atributos, modificadores e PV não são calculados. | Integrar geração de atributos e M06/M07, sem inventar regras ausentes. |
| MEC-002 | Alta | Características de classe são rótulos demonstrativos. | Integrar catálogo de habilidades e efeitos reais. |
| NET-001 | Alta | Não cria nem salva personagem no servidor. | Integrar autenticação, validação autoritativa, rede e M13. |
| MOD-001 | Alta | Moderação multilíngue não integrada. | Integrar serviço autoritativo, avisos localizados e denúncias. |
| A11Y-001 | Média | Acessibilidade não auditada. | Auditar contraste, teclado e leitores de tela. |
| TEST-001 | Alta | Sem teste visual real em navegador/Android. | Implantar preview isolado e testar tamanhos e interações. |
| AUDIO-001 | Média | Síntese procedural não é tema musical final. | Compor tema original/licenciado e verificar licença/atribuição. |

## Regras que não podem regredir
1. Primeira referência = composição-base; segunda = refinamento. São complementares.
2. Não retornar à antiga demonstração genérica.
3. Nome vazio; Ikser é referência visual, nunca nome padrão.
4. Primeiro nome obrigatório; sobrenome opcional.
5. Sexo/apresentação e características respeitam a lore de cada raça.
6. Cosméticos não modificam atributos.
7. Classe nível 1; guilda distinta, elegível no nível 5 (6.500 XP) após rito.
8. Não inventar bônus raciais/origens nem regras de atributos sem catálogo validado.
9. Não mesclar PR nem substituir Pages de produção antes de teste e aprovação.
10. Distinguir verificação estática, teste executado, teste aprovado e validação em dispositivo.

## Próxima sequência técnica
1. Substituir arte provisória do herói e cenário.
2. Criar presets distintos e sincronizados.
3. Validar fluxo de entrada e criação em preview isolado.
4. Integrar catálogos e cálculos D&D confirmados.
5. Integrar moderação, servidor e persistência.
6. Testar em navegador e Android antes de solicitar aprovação.


### 2026-12-21 — Primeiro ativo pictórico do protagonista
- Gerada arte original de corpo inteiro usando exclusivamente as duas referências aprovadas: a primeira como composição/identidade principal e a segunda como refinamento de aparência. Não foram consultados exemplos visuais da web.
- Removido o fundo da arte para permitir composição sobre o cenário; ativo salvo em `assets/art/hero-warrior.png`.
- Substituída a ilustração vetorial visível do protagonista pela arte pictórica. O SVG antigo foi mantido oculto apenas como suporte transitório para não quebrar os vínculos dos controles de aparência existentes.
- Custo informado pelo gerador: 0 créditos; remoção de fundo: 0 créditos.
- **Verificado:** geração concluída, recorte sem fundo concluído, arquivo armazenado como blob no GitHub e marcação HTML preparada para exibir o novo ativo.
- **Não validado:** renderização em navegador/Android, escala final na composição, sincronização visual dos controles cosméticos com a nova arte e qualidade final do recorte em todos os contornos.
- **Limitação conhecida:** enquanto os controles antigos ainda alteram o SVG oculto e o retrato auxiliar, não se deve afirmar que todas as opções modificam a nova arte pictórica. Abrir VIS-005 para sincronização real dos presets com o protagonista.

## Novo bug registrado
| ID | Prioridade | Problema | Próxima ação |
|---|---|---|---|
| VIS-005 | Alta | Arte pictórica central ainda não recebe as alterações de cabelo, rosto, barba, pele, corpo e equipamento; os controles permanecem ligados ao SVG auxiliar. | Produzir camadas/variantes compatíveis ou sprites/overlays aprovados e mapear cada controle sem degradar a arte-base. |


### 2026-12-21 — Cenário pictórico da criação de personagem
- Gerada uma segunda arte de ambiente após rejeitar a primeira saída: a primeira tentativa continha personagem e texto pseudo-interface e foi descartada, sem integração. A segunda saída é somente arquitetura/cenário, sem personagem ou interface.
- A nova imagem foi produzida usando exclusivamente as duas referências aprovadas pelo usuário; nenhuma referência visual externa foi pesquisada.
- Arquivo adicionado: `assets/art/fortress-courtyard.jpg`. A cena CSS usa a imagem como fundo e desativa o SVG ambiental antigo.
- Custo informado pelo gerador: 0 créditos.
- **Verificado:** saída visual inspecionada; cenário sem texto, personagens ou painéis; blob criado no GitHub; CSS atualizado para usar a imagem.
- **Não validado:** renderização real no navegador/Android, equilíbrio de contraste com painéis, escala do protagonista sobre o chão e desempenho em rede móvel.
- **Correção de qualidade:** saída inicial com elementos indevidos registrada como tentativa descartada, não promovida a ativo do jogo.

## Novo bug / item de validação
| ID | Prioridade | Problema | Próxima ação |
|---|---|---|---|
| VIS-006 | Alta | Cenário pictórico e personagem agora compõem a cena, mas ainda não há validação de alinhamento, proporção, recorte e legibilidade em viewport real. | Testar em navegador desktop e Android horizontal; ajustar focal point, altura do personagem e overlays após evidência visual. |


### 2026-12-21 — Correção da regra de fundo pictórico
- Corrigida a declaração CSS `.scene`: duas declarações `background` estavam concatenadas sem separador, tornando a regra inválida e impedindo a aplicação confiável do cenário.
- A regra agora mantém os gradientes de vinheta e a imagem `assets/art/fortress-courtyard.jpg` em uma única declaração válida.
- Atualizado o README para remover afirmações antigas de que a prévia central ainda era SVG ou de que a página pública já havia sido substituída.
- **Verificado no código:** nome inicial vazio; doze classes; oito etapas; ativo pictórico referenciado; cenário referenciado.
- **Pendente:** validar execução em navegador real e Android; VIS-005 (controles cosméticos ainda não alteram integralmente a arte PNG); integração de ficha/servidor permanece fora do escopo desta demonstração.
- **Novo item:** CSS-001 — regra de fundo concatenada. Estado: corrigido estaticamente; aguarda CI.


### 2026-12-21 — Paisagem e refinamento funcional do criador
- Adicionado manifesto PWA com `orientation: landscape` e apresentação fullscreen; a tela START solicita fullscreen e bloqueio de orientação horizontal após gesto do usuário.
- A tela de criação também oferece tentativa explícita de entrar em paisagem quando o navegador abre em retrato. A API pode ser recusada pelo navegador; a alternativa manual permanece.
- Corrigido o `min-height: 420px` que podia cortar a interface em celulares horizontais com altura menor.
- Separados os campos de sexo e apresentação visual para Humano, sem atribuir regras mecânicas a essas escolhas.
- O retrato lateral agora recebe as escolhas de formato facial, cabelo, barba, tom de pele e olhos; os ajustes corporais refletem-se no enquadramento. A arte central de corpo inteiro continua sendo a arte-base, sem fingir que os cosméticos alteram pixels que não alteram.
- As doze classes e as quantidades/listas de perícias continuam alinhadas ao catálogo M06. Não foram criadas regras de atributos, ancestrais ou origens ausentes.
- **Não executado:** teste visual em navegador real e Android; bloqueio de orientação depende de suporte do navegador/instalação PWA.
- **Pendente:** cena animada do rio e da cidade. M03/M09 definem a praça, edifícios, portão e topologia, mas não definem curso/posição do rio nem uma composição visual de margem; não inventar geografia. A animação cinematográfica do fundo fica adiada até existir a referência/topologia aprovada.
- **Pendente:** VIS-005/VIS-007 — variantes pictóricas do corpo inteiro e sincronização total dos cosméticos/classes dependem de novos ativos artísticos; preservar a arte-base aprovada.


### 2026-12-21 — Revisão dos presets e cena de abertura
- Revisados os cinco presets de rosto, cabelo, barba, marcas e equipamento. Corrigida a condição de seleção dos arrays: os nomes internos recebidos eram singulares, mas a função comparava plurais; agora cada miniatura usa sua variação real.
- A prévia lateral passou a apresentar marcas cosméticas e sinais de idade, além de pele, olhos, cabelo, barba e paleta de equipamento.
- Produzido um estudo de movimento de 5 s / 16:9 / 720p para a abertura: Daggerford fortificada junto ao rio, ponte de pedra, névoa fluvial, árvore central e luzes quentes. Inspecionados quatro quadros; arquitetura estável e movimento sutil de água/névoa. Custo: 0 créditos, uso de 1 das 2 gerações de vídeo gratuitas disponíveis.
- **Não integrado ao site:** a entrega do vídeo foi gerada e está disponível na biblioteca do projeto Magnific, mas o link de download temporário não pôde ser recuperado pelo ambiente de integração para versionamento no GitHub. Não inserir URL privada/temporária no site.
- **Próximo passo da abertura:** importar o MP4 ao repositório e configurar loop silencioso, poster e fallback estático assim que o arquivo puder ser transferido; preservar o carregamento de 30 segundos sem alteração.
- **Pendente funcional do criador:** a arte de corpo inteiro permanece a variante masculina de guerreiro. Retrato e controles laterais foram sincronizados, mas variações pictóricas completas para sexo/apresentação e doze classes exigem novos ativos de corpo inteiro. Não declarar o criador totalmente integrado até isso ser resolvido.


#### Evidência CI — 2026-12-21
- Workflow `Validate browser demo` executado no commit da branch: run [50796031738](https://github.com/flaviogalindoadsenac-art/daggerford-demo/actions/runs/50796031738).
- Job `static-validation`: **success**; checkout e etapa de validação concluídos.
- O teste verificou manifesto paisagem, solicitação de bloqueio horizontal, aviso/ação na tela inicial, controles do retrato, nome vazio, doze classes, oito etapas, fundo pictórico, ativos e sintaxe JavaScript.
- Esta evidência não representa teste visual em navegador ou aparelho Android.


---

### 2026-12-23 — Canal público de relatos e revisão da PR #3

- Branch inspecionada: `feature/landscape-intro-character-refinement`; PR #3 permanece aberta, em rascunho e não mesclada. Não houve comentários nem revisões formais registrados na consulta.
- Commit-base observado na revisão: `1948551cce68744accd453d5753d2832d17ad6e8`. A execução do workflow **Validate browser demo** para esse commit terminou com conclusão `success`: [run 50796119622](https://github.com/flaviogalindoadsenac-art/daggerford-demo/actions/runs/50796119622). Trata-se de validação estática, não de teste visual em navegador ou Android.
- Adicionado `.github/ISSUE_TEMPLATE/bug_report.yml`: formulário público com área do problema, navegador/dispositivo opcional, passos, resultado esperado/observado e confirmação obrigatória de privacidade. O formulário alerta que issues são públicas e proíbe dados pessoais/sensíveis, credenciais, links privados, logs e anexos de diagnóstico.
- README atualizado para apontar para a branch/PR atual e oferecer acesso direto ao formulário. O aviso informa que os relatos são públicos e que não se devem anexar diagnósticos ou informações privadas.
- **Verificado na API do GitHub:** arquivo criado na branch da PR; README atualizado na mesma branch. Nenhuma alteração foi feita no repositório principal privado, nenhuma publicação/Pages foi alterada e a PR não foi mesclada.
- **Pendente:** aguardar a CI após estes commits; testar o formulário na interface do GitHub; executar teste visual real do intro/criador em navegador e Android horizontal; integrar o vídeo cinematográfico somente quando o MP4 estiver disponível no repositório; produzir variantes pictóricas completas do protagonista sem substituir a composição aprovada.
- **Limite de privacidade:** o canal é público por natureza do GitHub Issues. O formulário reduz a solicitação de dados e avisa sobre exposição, mas não é um canal confidencial nem um sistema privado de suporte.


### 2026-12-23 — Verificação automatizada do formulário de relatos

- O workflow `.github/workflows/validate-demo.yml` foi ampliado para verificar a presença do aviso de que os relatos são públicos, a proibição de anexar logs e a confirmação obrigatória de privacidade no formulário.
- Removida a dependência de um rótulo GitHub específico no formulário, evitando depender de um label cuja existência não foi confirmada.
- Commit do formulário sem rótulo: `5e9c5149bef22f000cd4b5026498531b22c50848`.
- Execução de validação iniciada para esse commit: [run 51328396199](https://github.com/flaviogalindoadsenac-art/daggerford-demo/actions/runs/51328396199). No momento deste registro, o job ainda estava em andamento; não declarar aprovação até a conclusão.
- O formulário e os documentos foram conferidos novamente na branch da PR. A PR segue draft; não houve merge nem alteração de publicação.
