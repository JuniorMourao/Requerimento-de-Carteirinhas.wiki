# UC03 - Consultar Requisição de Carteirinha

### Versão 1.0

### Histórico da Revisão

| Data| Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 23/03/2017 | 1.0 | Criação do documento | Júnior Mourão |

## Descrição

Este caso de uso permite a consulta de uma requisição de carteirinha.

## Ator

Usuário

## Pré-Condições

Nenhuma

## Fluxo Básico

1. O usuário escolhe a opção de consultar Requisição de Carteirinha.
2. O sistema solicita ao Usuário os dados do aluno para consulta.
3. O Usuário preenche os campos para consulta.
4. O sistema valida os resultados da consulta [FE01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-UC03-Consultar-Requisi%C3%A7%C3%A3o-de-Carteirinha#fluxo-de-exce%C3%A7%C3%A3o).
5. O sistema apresenta os resultados da consulta. [FE02](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-UC03-Consultar-Requisi%C3%A7%C3%A3o-de-Carteirinha#fluxo-de-exce%C3%A7%C3%A3o)
6. O sistema apresenta os dados do aluno.
7. . O sistema exibe os dados atuais da requisição do aluno [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o).
8. O caso de uso é encerrado.

## Fluxos Alternativos

Não há.

## Fluxo de Exceção

FE01 - Dados Inválidos

1. Caso os campos não estejam de acordo com [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o), o sistema exibe uma mensagem informando o ocorrido [ME03](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#mensagens).
2. O sistema volta ao passo 2 do fluxo principal.

FE02 - Requisição do aluno não encontrada

1. O sistema apresenta uma mensagem para o usuário. [ME02](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#mensagens)
2. O sistema volta ao passo 2 do FB.

FE03 - Campos obrigatórios em branco no cadastro.

1. Caso os campos não estejam de acordo com [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o), o sistema exibe uma mensagem informando o ocorrido [ME04](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#mensagens).
2. O sistema volta ao passo 2 do fluxo principal.