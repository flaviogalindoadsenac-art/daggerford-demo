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


## Criação de personagem — build de trabalho 0.3

A tela de criação agora apresenta as doze classes do catálogo de Daggerford: Bárbaro, Bardo, Clérigo, Druida, Guerreiro, Monge, Paladino, Patrulheiro, Ladino, Feiticeiro, Bruxo e Mago.

A seleção mostra o dado de vida, resistências, proficiências de armadura e armas, característica inicial e guilda de referência de cada classe. O jogador escolhe a quantidade exigida de perícias entre as opções permitidas para aquela classe. O dado de vida máximo é exibido como PV base de nível 1; Constituição e distribuição completa de atributos ainda precisam ser definidos na etapa seguinte da criação.

A guilda exibida é apenas a instituição associada à classe: a filiação formal continua condicionada ao nível 5 ou superior e ao rito correspondente, conforme as regras documentadas no repositório principal.

## Estado e limites desta build

- A criação agora utiliza as doze classes reais do catálogo de Daggerford, em vez de estilos genéricos de treinamento.
- A seleção de perícias respeita as listas e quantidades do catálogo de classes.
- A ficha da demonstração ainda não é uma ficha completa: raça, origem, distribuição de atributos, equipamento inicial, magias preparadas/conhecidas e progressão completa ainda precisam de etapas próprias.
- O tutorial de combate continua sendo uma simulação local separada; ainda não está conectado ao CombatEngine Godot nem aplica todas as características de classe. Não considerar o sistema de combate definitivo.
- A demo não salva a ficha e não substitui os módulos oficiais.
- Arte da praça ainda é estudo vetorial provisório, não o acabamento 2.5D/pictórico final.
- Nenhum teste em navegador/Android foi executado nesta alteração; requer validação funcional antes de integrar à versão principal.


## Demo 0.4 — mapa de Daggerford com os 11 edifícios oficiais

A praça agora expõe os onze edifícios cadastrados em `godot/scripts/npc/daggerford_location_catalog.gd` do repositório principal, além da Praça do Pé de Jambo:
- Estalagem;
- Casa de Faelen e Phaedra;
- Padaria;
- Forja do Ferreiro;
- Santuário;
- Posto da Guarda;
- Loja de Artigos Gerais;
- Peixaria;
- Ervanário;
- Carpintaria;
- Estábulo.

Os destinos aparecem em um diretório interativo no HUD e como marcadores clicáveis na cena. Selecionar um destino move o personagem até o ponto de aproximação e apresenta uma descrição contextual. O contador acompanha a exploração dos onze edifícios e da praça.

**Limite visual desta atualização:** os onze locais estão mapeados e interativos na demo, mas nem todos possuem fachada individual ou interior renderizado. A arquitetura detalhada ainda precisa ser produzida para os edifícios que hoje aparecem apenas como pontos de interesse; não confundir o mapa lógico oficial com arte final pronta. O mapa principal Godot já registra onze edifícios, enquanto esta demo de navegador é uma representação resumida.

A seleção das doze classes e a tela de criação permanecem na mesma branch. O combate ainda é uma simulação local, sem integração com o CombatEngine Godot. Não houve teste real em navegador/Android nem publicação Pages confirmada nesta alteração.
