# Crônicas de Daggerford — demonstração pública

Esta é uma demonstração independente para navegador. O repositório público contém somente os arquivos necessários à demonstração; o código-fonte principal do jogo permanece no repositório privado.

## Direção visual aprovada

A primeira referência do projeto define a composição-base (classes à esquerda, personagem em corpo inteiro ao centro, fortaleza ao fundo e painel ornamentado à direita). A segunda referência define o refinamento de aparência. As duas são complementares e estão versionadas em `assets/art/`.

A cena usa arte pictórica original do protagonista e da fortaleza, produzida a partir exclusivamente dessas referências. A demonstração declara orientação preferencial paisagem no manifesto PWA e tenta bloquear a orientação horizontal após a interação inicial. Em navegadores que não permitem a API, mantém aviso de rotação.

## Fluxo disponível

1. Tela inicial com o título **Crônicas de Daggerford** e botão **START**.
2. Carregamento rúnico de 30 segundos.
3. Música procedural sintetizada no navegador, iniciada após interação do usuário.
4. Criação de personagem com doze classes, oito etapas, nome inicialmente vazio, primeiro nome obrigatório e sobrenome opcional.
5. Exibição de dados de classe e seleção da quantidade de perícias indicada para cada classe.

## Regras e limites

- A classe é escolhida no nível 1; guilda é instituição separada, com elegibilidade no nível 5 (6.500 XP) após rito.
- A fórmula de PV iniciais é máximo do dado de vida + modificador de Constituição (mínimo 1), mas a ficha completa ainda não é calculada porque o fluxo de atributos não está integrado.
- Humano e Soldado são as únicas opções provisórias nesta prévia. Não são inventadas regras para outras raças ou origens.
- A ilustração central pictórica é o ativo principal. Parte dos controles cosméticos ainda está ligada ao SVG auxiliar oculto e, portanto, não altera de forma completa a arte pictórica. Isso permanece registrado como VIS-005.
- A demonstração não cria, envia ou salva fichas no servidor; não está integrada ao multiplayer, combate definitivo ou persistência.
- A validação automatizada verifica estrutura, sintaxe e ativos. A validação visual em aparelhos Android físicos ainda depende de teste no dispositivo.

## Desenvolvimento

Branch de trabalho: `feature/landscape-intro-character-refinement` (PR #3, ainda em rascunho). Consulte o [caderno de bugs e notas de correção](docs/validation/bug-notebook-and-patch-notes.md) para limitações e evidências.

## Relatar um problema

Use o [formulário público de relato de erro](https://github.com/flaviogalindoadsenac-art/daggerford-demo/issues/new?template=bug_report.yml). Os relatos são issues públicas do GitHub. **Não envie dados pessoais, credenciais, links privados, logs, arquivos de diagnóstico ou informações do repositório privado.** Capturas de tela são opcionais e devem mostrar somente a demonstração pública, sem dados pessoais. O formulário não solicita nem coleta logs ou diagnósticos internos.
