# Crônicas de Daggerford — Demo jogável

Protótipo independente para navegador, responsivo para desktop e Android, sem dependências externas ou serviços pagos.

## Fluxo jogável atual — build 0.2

1. Criação de personagem: nome, estilo de treinamento (lâmina, arco ou foco) e traço visual (manto, couro ou armadura). As opções são experimentais e não fixam a classe oficial do RPG.
2. Chegada à Praça do Pé de Jambo, com deslocamento por toque/clique e pontos de interesse.
3. Tutorial de combate por turnos contra um sentinela de treino: atacar, defender ou usar uma poção.
4. Desfecho de vitória ou derrota conforme as ações escolhidas.
5. Conversas na cidade com Ilyria Ilarion e moradores, com textos diferentes conforme o resultado. A cidade mantém sua rotina; a vitória não é obrigatória para continuar.
6. Exploração dos pontos conhecidos: Estalagem, Peixaria e Praça do Pé de Jambo.

## Abrir localmente

Abra `index.html` em um navegador moderno. Não requer instalação, login ou conexão com serviços externos.

## Controles

- Desktop: mouse e teclado para interagir com a interface.
- Android: toque nos botões e pontos de interesse; a interface se adapta a telas estreitas.

## Direção visual

A demo mantém a composição isométrica sombria já existente como estudo visual. O alvo final continua sendo fantasia sombria 2.5D, com materiais mais ricos, iluminação dramática, arquitetura medieval detalhada e acabamento compatível com as referências estéticas aprovadas: Diablo II: Resurrected e Baldur's Gate 3. A arte vetorial atual ainda é provisória e não deve ser confundida com a qualidade final. Pixel arts anteriores permanecem preservadas como troféus, quadros e miniaturas colecionáveis.

## Limitações explícitas

- Combate é uma simulação didática local, não usa ainda o CombatEngine/Godot.
- Personagem não é persistido e as escolhas não definem a classe oficial.
- Não há pathfinding, colisão real, animações de personagem final, inventário funcional, multiplayer ou salvamento.
- Diálogos de vitória/derrota são ramificações demonstrativas; não alteram o cânone dos personagens ou da família da Estalagem.
- A publicação via GitHub Pages só deve ser considerada disponível após uma execução de deploy bem-sucedida e confirmação da URL pública.

Esta demonstração contém somente arquivos próprios do protótipo; não expõe o código-fonte privado do jogo.
