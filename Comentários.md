# Devolutiva formativa — B4 da SA

**Estudante:** Yann  
**Turma:** Rio Negrinho — Tarde  
**Unidade Curricular:** Programação de Aplicativos  
**Projeto:** Streaming Horror 3D  
**Atividade:** Banco de dados e operações CRUD  
**Referência da revisão:** 02/12/2026  
**Arquivo analisado:** `codigo/app.py`

## O que você já conseguiu desenvolver

Yann, seu projeto apresenta uma proposta diferente dos demais sistemas desenvolvidos na turma, combinando uma aplicação Flask com funcionalidades de jogo desenvolvidas em Pygame.

Nesta etapa, a integração do SQLite permitiu acrescentar persistência às contas dos jogadores e ao registro da quantidade de partidas.

Apesar de o jogo possuir uma implementação extensa, a avaliação atual está relacionada especificamente à organização, manipulação e persistência das informações.

Pontos positivos identificados:

- Implementação do banco de dados SQLite.
- Criação da tabela `usuarios`.
- Utilização de identificador automático.
- Definição do e-mail como informação única.
- Cadastro de usuários por meio de INSERT.
- Consulta das informações durante a autenticação.
- Utilização de consultas parametrizadas.
- Tratamento de duplicidades no cadastro.
- Atualização da quantidade de partidas com UPDATE.
- Integração das operações de banco com as rotas Flask.

## Comparação com a devolutiva anterior

### 1. Persistência das contas — ATENDIDO

O cadastro e a quantidade de partidas passaram a ser armazenados no SQLite.

### 2. Integração entre banco e jogo — EVOLUÇÃO IDENTIFICADA

A rota `/jogar` realiza uma atualização das informações associadas ao usuário.

Dessa forma, o banco passou a registrar uma informação relacionada à utilização do jogo.

### 3. Implementação completa do CRUD — PARCIALMENTE ATENDIDO

Foram identificadas operações de criação, consulta e atualização.

Entretanto, não foi identificado um comando DELETE para gerenciamento dos registros.

### 4. Segurança das senhas — PENDENTE

A devolutiva anterior já havia recomendado a utilização de hash.

O código atual ainda armazena e compara as senhas diretamente.

## O que precisa ser corrigido

### 5. Proteger o armazenamento das senhas

Durante o cadastro, a senha informada pelo usuário é armazenada diretamente na tabela.

Durante o login, o código utiliza uma comparação semelhante a:

    resultado[0] == senha

Isso significa que a aplicação compara o conteúdo armazenado com o texto digitado pelo usuário.

Essa prática não é adequada para um sistema de autenticação.

**Como melhorar:** utilizar as funções disponibilizadas pelo Werkzeug.

Exemplo:

    from werkzeug.security import (
        generate_password_hash,
        check_password_hash
    )

Durante o cadastro:

    senha_hash = generate_password_hash(senha)

O valor `senha_hash` deverá ser armazenado no banco.

Durante a autenticação:

    check_password_hash(senha_hash, senha)

A função verifica a senha sem precisar armazenar seu conteúdo original.

Utilize uma base fictícia para demonstrar essa alteração. Não utilize senhas pessoais durante os testes.

### 6. Completar o CRUD da conta

O sistema permite registrar uma conta, consultar suas informações e atualizar a quantidade de partidas.

Entretanto, o gerenciamento ainda pode ser ampliado.

Sugestão:

- Create: cadastrar jogador.
- Read: consultar informações do perfil.
- Update: alterar informações da conta.
- Delete: excluir uma conta de teste.

A exclusão deverá exigir autenticação e confirmação do usuário.

Não é necessário implementar um novo módulo extenso de jogo para concluir essa etapa.

### 7. Definir o significado do contador de partidas

A rota `/jogar` atualiza o campo `partidas_jogadas`.

É importante definir se esse campo representa:

- Partidas iniciadas.
- Partidas concluídas.
- Tentativas realizadas.
- Partidas vencidas.

Essas informações possuem significados diferentes.

Documente a regra adotada e garanta que o contador seja atualizado no momento correto.

## Oportunidades de melhoria

### 8. Separar o código do jogo e do banco

O arquivo `codigo/app.py` reúne diferentes responsabilidades:

- Rotas Flask.
- Autenticação.
- Operações SQLite.
- Inicialização do jogo.
- Renderização gráfica.
- Estados e interações do Pygame.

Essa concentração dificulta a localização de determinadas funcionalidades.

Sugestão de organização:

    codigo/
        app.py
        database.py
        usuarios.py
        jogo.py
        templates/
        static/

Realize essa separação gradualmente, evitando comprometer as funcionalidades existentes.

### 9. Documentar a comunicação entre Flask e Pygame

Explique no README como o usuário inicia o jogo pela interface web e como as informações são atualizadas no banco.

Inclua também as dependências e os comandos necessários para executar cada componente.

## Testes recomendados

| Teste | Resultado esperado |
|---|---|
| Cadastrar uma conta fictícia | O usuário recebe um identificador |
| Cadastrar novamente o mesmo e-mail | A duplicidade é impedida |
| Consultar a senha após implementar hash | O banco não contém a senha original |
| Informar senha incorreta | A autenticação é rejeitada |
| Iniciar duas partidas | O contador respeita a regra definida |
| Reiniciar a aplicação | A conta e o contador permanecem registrados |
| Excluir uma conta de teste | A conta deixa de permitir autenticação |

## Prioridades para a próxima versão

- [ ] Corrigir imediatamente o armazenamento das senhas.
- [ ] Completar o CRUD de usuários.
- [ ] Definir a regra do contador de partidas.
- [ ] Separar as operações de banco do código do jogo.
- [ ] Documentar a execução do Flask e do Pygame.
- [ ] Demonstrar a persistência das informações.

## Mensagem final

Yann, a proposta do Streaming Horror 3D é criativa e apresenta uma quantidade significativa de funcionalidades.

Entretanto, nesta atividade, a prioridade não é a complexidade gráfica ou a quantidade de recursos disponíveis no jogo.

O principal objetivo é demonstrar que você compreende como cadastrar, consultar, atualizar e excluir informações de maneira segura e persistente.

Aproveite o sistema de contas que já foi desenvolvido para completar o CRUD.

A segurança das senhas deve ser corrigida antes da entrega final, pois essa observação já havia sido apresentada anteriormente.

Concentre-se nesses ajustes sem ampliar desnecessariamente o escopo do jogo.
