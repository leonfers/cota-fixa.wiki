### Objetivo:
* Criar uma aplicação simples lidando com custo de probalidade.
### Descrição:
* prova de conceito de cálculo de valor de propabilidade em cotas fixas de apostas esportivas.
### Requisitos:
* A casa gestora deve possuir um saldo
* Deve ser possível adicionar "Eventos" que possuem cotas fixas de apostas individuais.
* O valor das cotas deve aumentar ou diminuir a fim de sempre entregar um saldo positivo para a casa gestora.
* O calculo da cota é refeito sempre que uma nova cota é comprada.
* Ao se encerrar um evento o saldo das cotas compradas ganhadoras deve ser removido do saldo da casa gestora.
* Ao final da execução deve se listar todas as transações que aconteceram.
* Devem ser criados testes para validar esses cenários

### Requisitos funcionais:
* Aplicação de linha de comando
* Não precisa de persistencia entre execuções do programa
* Aplicação feita em Rust
* Adicionar comando de teste com dados gerados aleatoriamente