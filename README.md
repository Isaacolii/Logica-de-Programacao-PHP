# Lógica de Programação em PHP

Dois exercícios de lógica resolvidos em PHP: contagem com laço e condição, e divisão com arredondamento para cima.

## Exercícios

### Altura Mínima

Carlitos tem 120 cm. Há 6 brinquedos, cada um com uma altura mínima. Em quantos ele pode andar?

- Percorre as alturas mínimas com um `for`.
- Conta os brinquedos em que `altura_carlitos >= altura_minima`.
- Resultado para os dados do exercício: **3 brinquedos**.

### Teleférico

Quantas viagens de teleférico são necessárias para levar 55 alunos, com 12 cabines?

- Alunos por viagem, como no enunciado: `cabines − 1 = 11`.
- Viagens: `ceil(55 / 11)`.
- Resultado: **5 viagens**.

## Tecnologias

PHP

## Como executar

Com o PHP instalado, rode cada arquivo no terminal:

```bash
php "Altura Mínima"
php "Teleférico"
```

## Contexto

Primeiros exercícios de lógica de programação do curso de Sistemas de Informação, Universidade Federal do Amapá (Unifap), 2025.
