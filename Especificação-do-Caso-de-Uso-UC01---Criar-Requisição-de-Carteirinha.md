# UC01 - Criar Requisição de Carteirinha

### Versão 1.0

### Histórico da Revisão

| Data| Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 23/03/2017 | 1.0 | Criação do documento | Júnior Mourão |

## Descrição

Este caso de uso permite a criação de uma nova requisição de carteirinha.

## Ator

Usuário

## Pré-Condições

Não há.

## Fluxo Básico

1. Usuário escolhe a opção de criar Requisição de Carteirinha.
2. O sistema exibe ao Usuário o formulário de criação [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o).
3. O Usuário preenche os campos e solicita a confirmação do cadastro.
4. O sistema realiza a validação dos dados preenchidos de acordo com a obrigatoriedade [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o).
5. sistema realiza o cadastro da Requisição de Carteirinha.
6. O caso de uso é encerrado.

## Fluxos Alternativos

Não há.

## Pós Condições

Usuário criado.

## Fluxo de Exceção

FE01 - No passo 04 do fluxo básico, o sistema faz a validação dos campos. Caso os campos não estejam de acordo com a [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o), o sistema exibe uma mensagem informando o ocorrido [ME04 ou ME05](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#mensagens) e volta ao passo 2 do fluxo principal.