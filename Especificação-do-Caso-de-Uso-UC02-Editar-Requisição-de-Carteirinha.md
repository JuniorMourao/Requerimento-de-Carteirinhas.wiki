# UC02 - Editar Requisição de Carteirinha

### Versão 1.0

### Histórico da Revisão

| Data| Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 23/03/2017 | 1.0 | Criação do documento | Júnior Mourão |

## Descrição

Este caso de uso permite a edição de uma requisição de carteirinha.

## Ator

Usuário

## Pré-Condições

Pelo menos uma requisição de carteirinha cadastrada no sistema.

## Fluxo Básico

1. O usuário executa o Caso de Uso [Consultar Requisição de Carteirinha](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Especifica%C3%A7%C3%A3o-do-Caso-de-Uso-UC03-Consultar-Requisi%C3%A7%C3%A3o-de-Carteirinha#fluxo-b%C3%A1sico).
2. O Usuário escolhe a opção editar.
3. O Usuário edita o(s) campo(s) desejado(s) e solicita a confirmação da alteração.
4. O sistema realiza a validação dos dados preenchidos [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o).
5. O sistema realiza a alteração da requisição de carteirinha.
6. O caso de uso é encerrado.

## Fluxos Alternativos

Não há.

## Fluxo de Exceção 

FE01 - Dados Inválidos

1. Caso os campos não estejam de acordo com [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o), o sistema exibe uma mensagem informando o ocorrido [ME03](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#mensagens).
2. O sistema volta ao passo 3 do fluxo principal.