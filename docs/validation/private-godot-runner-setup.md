# Validação Godot do repositório privado

Este procedimento usa o runner hospedado gratuito do repositório público para executar testes do projeto privado. O código do jogo é baixado apenas durante a execução do job; não é copiado para o histórico Git deste repositório.

## Pré-requisito: credencial somente de leitura

1. No GitHub, abra **Settings → Developer settings → Personal access tokens → Fine-grained tokens**.
2. Crie um token com acesso **Only select repositories** e selecione somente `flaviogalindoadsenac-art/cronicas-de-daggerford`.
3. Em **Repository permissions**, conceda somente **Contents: Read-only**. Não conceda permissões de escrita, Actions, administração ou outros repositórios.
4. Copie o token uma única vez. Não o envie por chat, não o coloque em arquivos e não o publique.
5. No repositório público `daggerford-demo`, abra **Settings → Secrets and variables → Actions → New repository secret**.
6. Crie o secret com o nome exato `DAGGERFORD_PRIVATE_READ_TOKEN` e cole o token no campo de valor.

## Executar os testes

1. Abra a aba **Actions** do repositório público.
2. Selecione **Validate private Godot project (free public runner)**.
3. Clique em **Run workflow**.
4. Escolha explicitamente `m10` para validar animais, genética, interface, persistência e integração ENet. `m10` também é a opção padrão do formulário; confira o campo antes de clicar em **Run workflow**. Para repetir M09, selecione `m09`. `regression` roda a suíte ampla.
5. No log do passo **Run selected Godot suite**, confirme a linha `Selected validation suite: m10` e depois confira cada linha `PASS:`. Um job verde sem essa confirmação não comprova a suíte desejada.
6. Consulte os resultados resumidos do job.

## Privacidade e custo

- O workflow só é iniciado manualmente; não é executado automaticamente em PRs ou pushes.
- O checkout do repositório privado usa a credencial como leitura e desativa a persistência das credenciais no Git local.
- A saída pública mostra somente aprovação/falha por teste. Logs detalhados do Godot são mantidos no runner e não são publicados como artefatos.
- Não são enviados arquivos privados, relatórios detalhados, artefatos ou cópias do projeto para este repositório.
- O repositório principal permanece privado.
- O workflow usa runner padrão hospedado em repositório público e não habilita plano, cobrança ou recurso pago.
- Revogue o token nas configurações do GitHub quando não precisar mais dele. Se expirar, crie outro com as mesmas permissões mínimas e atualize o secret.

## Limitações

O teste é executado em Linux headless com Godot 4.4.1. Isso valida scripts, configuração e testes automatizados; não substitui teste real em Android, validação visual ou teste de rede entre dispositivos físicos.
