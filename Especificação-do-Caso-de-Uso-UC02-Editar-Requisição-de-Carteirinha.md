# UC02 - Editar Requisição de Carteirinha

### Versão 1.0

### Histórico da Revisão

| Data| Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 23/03/2017 | 1.0 | Criação do documento | Júnior Mourão |

## Descrição

Este caso de uso permite a edição de uma requisição de carteirinha..

## Ator

Usuário

## Pré-Condições

Pelo menos uma requisição de carteirinha cadastrada no sistema.

## Fluxo Básico

1. O usuário escolhe a opção de consultar Requisição de Carteirinha.
2. O Usuário escolhe a opção para alterar uma Requisição de Carteirinha.
3. O sistema solicita ao Usuário os dados do aluno para consulta.
4. O sistema exibe os dados atuais da requisição do aluno [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o).
5. O Usuário altera o(s) campo(s) desejado(s) e solicita a confirmação da alteração.
6. O sistema realiza a validação dos dados preenchidos [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o).
7. sistema realiza a alteração da requisição de carteirinha.
8. O caso de uso é encerrado.

## Fluxos Alternativos

Não há.

## Fluxo de Exceção

FE01 - No passo 04 do fluxo básico, o sistema faz a validação dos campos. Caso os campos não estejam de acordo com a [RN01](https://github.com/JuniorMourao/Requerimento-de-Carteirinhas/wiki/Regras-de-Neg%C3%B3cio#requisi%C3%A7%C3%A3o), o sistema exibe uma mensagem informando o erro ocorrido e volta ao passo 2 do fluxo principal.