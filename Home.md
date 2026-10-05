# Rememo - Documento de Requisitos

## Visão geral
O sistema será uma aplicação web para criação, organização e revisão de flashcards.

O objetivo principal é permitir que o usuário transforme conhecimentos adquiridos durante seus estudos em cartões de pergunta e resposta, organizados em decks, e posteriormente revise esses cartões por meio de sessões de estudo.

## Objetivos
O objetivo principal é permitir que o usuário:

1. Crie sua conta.
2. Crie decks de estudo.
3. Cadastre flashcards dentro dos decks.
4. Inicie uma sessão de estudo.
5. Responda/relembre os cartões.
6. Informe se acertou ou errou.
7. Tenha os cartões reapresentados de acordo com seu histórico de estudo.

Já o objetivo secundário:

Criar uma base pessoal de conhecimento que possa ser revisitada regularmente. Em vez de registrar aprendizados em textos longos que provavelmente não serão revisitados, cada aprendizado deve poder ser transformado em uma pergunta objetiva.

## Escopo do MVP

### Gerenciamento de usuário
O usuário poderá se cadastrar na aplicação e acessar sua conta por meio de suas credenciais. Esse escopo inicial não engloba outras operações do usuário, como atualização cadastral ou exclusão de conta. **Ele inicialmente existe com o único objetivo de representar o owner de um deck e organizar a aplicação.**

### Decks

Um deck, como seu nome diz, é um conjunto de cartas (flashcards) que será usado como um agregador que ajudará o usuário a organizar seus estudos.

#### Criação de deck
A criação de um deck consistirá na informação do nome e uma descrição opcional. A associação ao usuário será feita de forma automática.

#### Listar decks
O usuário deve poder listar seus próprios decks. A listagem pode contar com o nome, descrição, quantidade de cards, data da última revisão no deck.

#### Visualizar deck
O usuário poderá acessar mais detalhes de seu deck, como: informações básicas, cards presentes no deck, quantidade de cards, quantidade de cards a revisar.

#### Editar deck
O usuário poderá editar as informações básicas de um deck, como seu nome e descrição.

#### Excluir deck
O usuário poderá excluir um deck, desde que seja o dono do mesmo.

