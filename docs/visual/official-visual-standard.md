# Padrão visual oficial — Crônicas de Daggerford

**Status:** duas referências aprovadas pelo usuário. Ambas são obrigatórias e complementares.

## Referência 1 — composição-base

![Referência principal de criação de personagem](../../assets/art/character-creation-reference.jpg)

Define a identidade visual, composição e hierarquia da tela:
- **Formato:** horizontal 16:9, responsivo. Em celulares, priorizar paisagem e orientar rotação quando necessário.
- **Painel esquerdo:** moldura medieval escura, lista vertical das doze classes, ícones próprios e seleção iluminada em dourado/âmbar.
- **Centro:** personagem em corpo inteiro, em primeiro plano, diante de fortaleza medieval, estandartes, fogo, vegetação e profundidade atmosférica.
- **Painel direito:** moldura ornamentada com retrato, nome, raça, origem e escolhas de aparência.
- **Rodapé:** Voltar e Próximo integrados ao acabamento.

## Referência 2 — refinamento da aparência

![Referência complementar de refinamento da aparência](../../assets/art/character-appearance-refinement.jpg)

A segunda imagem define o refinamento funcional do painel direito, sem substituir a composição principal:
- Presets;
- Corpo (estrutura, musculatura, altura e proporções);
- Rosto (presets, tom de pele, olhos e traços);
- Cabelo (estilo, cor e barba quando compatível);
- Marcas (cicatrizes, tatuagens e detalhes);
- Equipamento (prévia de armaduras, armas e vestimentas);
- Classe;
- Resumo.

A personagem permanece em destaque no centro; todas as opções devem atualizar a prévia. Os controles não devem apenas alterar rótulos ou estados selecionados.

## Linguagem de arte

Fantasia medieval sombria, realismo pictórico/cinematográfico, materiais ricos e legíveis, armadura de metal trabalhada, couro, tecido, pedra envelhecida, brasões, ornamentos discretos, fogo e luz dramática. A interface deve parecer parte do mundo, não um formulário web genérico.

## Regras de personagem e D&D

- Ikser é somente a identidade do guerreiro retratado na primeira referência. Nunca preencher automaticamente o nome de novos personagens.
- Primeiro nome obrigatório e vazio por padrão; sobrenome opcional.
- As opções de sexo/gênero e características físicas devem respeitar a lore de cada raça. Não assumir que todas as raças usam o mesmo conjunto de opções.
- A classe é escolhida no nível 1; não confundir guilda com classe. Ingresso formal na guilda apenas a partir do nível 5 (6.500 XP) e após rito.
- Dado de vida, resistências, proficiências e perícias devem vir do catálogo M06. PV iniciais seguem M07: máximo do dado de vida + Constituição, mínimo 1.
- Aparência, altura visual, musculatura e marcas cosméticas não podem conceder bônus mecânicos.
- Não inventar regras de raça, origem ou geração de atributos enquanto os respectivos catálogos não estiverem definidos e integrados.

## Substituição e proibições

A antiga composição genérica/vetorial e a antiga praça como tela principal foram descontinuadas. Não as reutilizar nem oferecer como fallback. Pixel art histórica pode permanecer apenas como item colecionável dentro do universo, nunca como estilo visual principal.

## Estado atual da implementação

A branch contém uma reconstrução estrutural da tela de criação, com oito etapas, controles de aparência ligados à prévia SVG, seleção de classe e validação de perícias, além do fluxo de entrada de 30 segundos e música procedural no navegador. A prévia central ainda é arte SVG estilizada e não alcança a fidelidade pictórica da referência. Não declarar a tela final concluída até validação visual real em navegador e Android e integração da ficha/persistência.
