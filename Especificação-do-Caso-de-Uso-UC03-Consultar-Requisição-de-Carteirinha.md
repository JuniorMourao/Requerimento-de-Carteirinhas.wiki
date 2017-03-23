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
4. O sistema valida e apresenta os resultados da consulta [FE01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-UC02-Editar-Requisi%C3%A7%C3%A3o-de-Carteirinha/_edit#fluxo-de-exce%C3%A7%C3%A3o).
5. O sistema apresenta os dados do aluno.
6. . O sistema exibe os dados atuais da requisição do aluno [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o).
7. O caso de uso é encerrado.

## Fluxos Alternativos

Não há.

## Fluxo de Exceção

FE01 - No passo 04 do fluxo básico, o sistema faz a validação dos campos. Caso os campos não estejam de acordo com a [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o), o sistema exibe uma mensagem informando o ocorrido [ME04 ou ME05](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#mensagens) e volta ao passo 2 do fluxo principal.