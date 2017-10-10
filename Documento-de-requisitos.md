# Documento de Requisitos do Sistema UnBer
### Versão 1.0

| Data | Versão | Descrição | Autores |  
|:----:|:------:|:---------:|:-------:|
|11/09/2017|0.1|Criação do esqueleto do documento|Vítor Cardoso|
|11/09/2017|0.2|Elaboração dos itens 1.1 e 2|Vítor Cardoso|
|11/09/2017|0.3|Elaboração dos requisitos RF01, RF02, RF03 e RF04|Vítor Cardoso|
|12/09/2017|1.0|Elaboração dos requisitos RF05, RF06, RF07, RN01, RN02 e RI01|Vítor Cardoso|

## Sumário

1. Introdução  
    1.1 Visão geral do documento.   
    1.2 Convenções, termos e abreviações.  
2. Descrição geral do sistema
3. Requisitos funcionais
4. Requisitos não-funcionais
5. Requisitos inversos
6. Referências

## 1. Introdução
### 1.1 Visão geral do documento
<p align="justify">
Este documento tem como função principal guiar os desenvolvedores durante o processo de desenvolvimento do software, especificando cada requisito funcional, não funcional e inverso, de forma a traçar um escopo bem definido para o sistema.
</p>

### 1.2 Convenções, termos e abreviações
- RF : Requisito Funcional.
- RN : Requisito Não-Funcional.
- RI : Requisito Inverso.

## 2. Descrição geral do sistema
<p align="justify">
O sistema em questão tem o principal objetivo de promover interações melhores e mais próximas entre os alunos de uma faculdade. Nessas interações, algum aluno expõe suas dificuldades em alguma área de conhecimento trabalhada na faculdade. Outros alunos mais experientes nessas áreas podem tomar conhecimento dessas dificuldades e selecionar quais alunos querem ajudar.</p>
<p align="justify">
O sistema irá trabalhar as demais questões relacionadas a essas interações, tais como, disponibilidade de horário dos envolvidos, recompensas, avaliação dos ajudantes e comunicação entre os envolvidos.
</p>

## 3. Requisitos funcionais
| Identificador | Descrição | Prioridade | Depende de |  
|:-------------:|:---------:|:----------:|:----------:|
|RF01|O sistema deve ser capaz de manter dados dos usuários|Alta||
|RF02|O sistema deve ser capaz de manter dados sobre as dificuldades dos alunos|Alta|RF01|
|RF03|O sistema deve ser capaz de relacionar um usuário (ajudado) com um usuário (ajudante)|Alta|RF01|
|RF04|O sistema deve manter dados sobre avaliações de qualidade dos ajudantes|Media|RF01, RF03|
|RF05|O sistema deve disponibilizar os pedidos de ajuda de todos alunos em uma página|Alta|RF02|
|RF06|O sistema deve ser capaz de realizar buscas de pedidos de ajuda por categorias como: área de conhecimento, horário de disponibilidade, recompensa|Baixa|RF02|
|RF07|O sistema deve criar um ranking dos melhores usuários ajudantes com base em suas avaliações|Baixa|RF01|

## 4. Requisitos não-funcionais
| Identificador | Descrição | Prioridade | Depende de |  
|:-------------:|:---------:|:----------:|:----------:|
|RN01|O sistema deve ser de fácil acesso aos estudantes.|Alta||
|RN02|O sistema deve possuir uma interface clara e simples|Media|||

## 5. Requisitos inversos
| Identificador | Descrição |  
|:-------------:|:---------:|
|RI01|O sistema não deve manter ou disponibilizar material para estudo de qualquer área do conhecimento.|

## Prioridade dos requisitos
1. RF01
2. RF02
3. RF05
4. RF03
5. RF04
6. RF06
7. RF07