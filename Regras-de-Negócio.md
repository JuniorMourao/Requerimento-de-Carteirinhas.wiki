# Regras de Negócio

### Versão 1.0

### Histórico da Revisão

| Data| Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 23/03/2017 | 1.0 | Criação do documento | Júnior Mourão |

### 1. Introdução

Esse documento descreve todas as regras de negócio referentes ao sistema de Requerimento de Carteirinhas - CA/COMP.

#### 1.1 Finalidade

Esse documento tem por objetivo descrever as regras de negócio estabelecidas no sistema de Requerimento de Carteirinhas - CA/COMP.

#### 1.2 Visão Geral

Este documento está dividido nas seguintes seções: Introdução, Descrição das Regras de Negócio e Informações Extras.

### 2. Descrição das Regras de Negócio

Nesta seção serão listadas as regras de negócios que devem ser atribuídas ao sistema para o seu correto funcionamento. Cada Regra de negócio está identificada por um código denominado RN e o número da mesma.

##### Requisição
| ID | Descrição |
| --- | --- |
| RN01 | O usuário durante a realização do cadastro no sistema, deverá informar os seguintes campos a serem preenchidos no cadastro: |

| Campo | Formato | Obrigatoriedade |
| --- | --- | --- |
| Nome do Aluno | Texto | Sim |
| Matrícula | Numérico | Sim |
| Telefone | Texto | Não |
| Email | email@exemplo.com| Sim |
| Data Atual | dd/mm/yyyy| Sim |

### 3. Informações Extras
#### MENSAGENS

* ME01 - “Deseja confirmar a exclusão?”
* ME02 - “Nenhuma aluno foi encontrado”
* ME03 - “Campos preenchidos incorretamente”
* ME04 - “Todos os campos obrigatórios devem ser preenchidos”

