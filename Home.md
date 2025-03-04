_Welcome to the exer_fabio wiki!_

# Wiki do Projeto: Exercícios e Desafios em Python

Bem-vindo à wiki do projeto! Aqui você encontrará informações detalhadas sobre a estrutura, funcionalidades, módulos e implementação do código. Este projeto foi desenvolvido para praticar e demonstrar conceitos de programação em Python, abrangendo desde operações básicas até desafios mais complexos.

Os exercícios aqui tratados foram um desafio do Prof. Dr. Fábio à turma do 1° semestre de Licenciatura em Computação da Universidade Federal Rural da Amazônia - UFRA

---

## **Índice**
1. [Visão Geral do Projeto](#visão-geral-do-projeto)
2. [Estrutura do Código](#estrutura-do-código)
3. [Funcionalidades](#funcionalidades)
   - [Aritmética Simples](#aritmética-simples)
   - [Estruturas de Seleção](#estruturas-de-seleção)
   - [Estruturas de Repetição](#estruturas-de-repetição)
   - [Matrizes e Listas](#matrizes-e-listas)
   - [Pequenos Desafios](#pequenos-desafios)
4. [Logging e Monitoramento](#logging-e-monitoramento)
5. [Como Contribuir](#como-contribuir)
6. [Executando o Projeto](#executando-o-projeto)

---

## **Visão Geral do Projeto**
Este projeto é uma coleção de exercícios e desafios em Python, organizados em módulos que cobrem diferentes tópicos de programação. O objetivo é fornecer uma plataforma para praticar conceitos básicos e avançados, como aritmética, estruturas de controle, manipulação de listas e matrizes, e resolução de problemas.

O projeto é totalmente interativo, com um menu principal que permite ao usuário selecionar e executar diferentes exercícios. Além disso, ele utiliza o módulo `logging` para registrar ações e erros, facilitando a depuração e o monitoramento.

---

## **Estrutura do Código**
O projeto está organizado em vários módulos Python, cada um responsável por uma categoria de exercícios. Abaixo está a estrutura detalhada:

### **Módulos Principais**
1. **`aritmetica.py`**:
   - Contém funções para cálculos matemáticos, como áreas, volumes, médias, conversões de unidades e funções trigonométricas.
   - Exemplos de funções: `area_retangulo()`, `volume_esfera()`, `celsius_fahrenheit()`.

2. **`estrutu_selec.py`**:
   - Implementa exercícios que envolvem estruturas de seleção (`if`, `else`, `elif`).
   - Exemplos de funções: `maior_valor()`, `peso_ideal()`, `formula_bhaskara()`.

3. **`estrutu_repeti.py`**:
   - Focado em estruturas de repetição (`for`, `while`).
   - Exemplos de funções: `tabuada_parcial()`, `fibonacci()`, `fatorial()`.

4. **`estrutu_matrizes.py`**:
   - Manipula listas e matrizes, com operações como ordenação, pesquisa e filtragem.
   - Exemplos de funções: `inversa_ordem()`, `prod_matriz()`, `somen_mulher()`.

5. **`pequenos_desafios.py`**:
   - Contém desafios práticos, como o jogo da velha, cálculo de tomadas disponíveis e análise de pontuação em basquete.
   - Exemplos de funções: `jogar()`, `desafio_tomadas()`, `pontu_basquete()`.

6. **`main.py`**:
   - O programa principal que gerencia o menu interativo e chama as funções dos outros módulos.

---

## **Funcionalidades**

### **Aritmética Simples**
- **Cálculo de Áreas**:
  - Retângulo, quadrado, triângulo, círculo.
  - Exemplo: `area_retangulo()` calcula a área de um retângulo com base e altura fornecidas pelo usuário.
- **Cálculo de Volumes**:
  - Esfera, cone.
  - Exemplo: `volume_esfera()` calcula o volume de uma esfera com base no diâmetro.
- **Conversões de Unidades**:
  - Milhas para quilômetros, Celsius para Fahrenheit.
  - Exemplo: `celsius_fahrenheit()` converte temperaturas entre as escalas Celsius e Fahrenheit.
- **Funções Matemáticas**:
  - Trigonométricas (seno, cosseno, tangente), exponenciais e logaritmos.
  - Exemplo: `trigonometricas()` calcula funções trigonométricas para um ângulo fornecido.

### **Estruturas de Seleção**
- **Comparação de Valores**:
  - Encontrar o maior ou menor valor em uma lista.
  - Exemplo: `maior_valor()` compara vários valores e retorna o maior.
- **Cálculo de IMC**:
  - Verifica se o usuário está abaixo do peso, no peso ideal ou acima do peso.
  - Exemplo: `peso_ideal()` calcula o IMC e fornece uma classificação.
- **Verificação de Triângulos**:
  - Verifica se três segmentos formam um triângulo e classifica-o (equilátero, isósceles, escaleno, retângulo).
  - Exemplo: `teste_triangulo()` verifica a possibilidade de formar um triângulo.

### **Estruturas de Repetição**
- **Tabuadas**:
  - Gera tabuadas de multiplicação.
  - Exemplo: `tabuada_parcial()` gera a tabuada de um número fornecido.
- **Sequência de Fibonacci**:
  - Gera a sequência de Fibonacci até um determinado termo.
  - Exemplo: `fibonacci()` gera e exibe a sequência.
- **Fatorial**:
  - Calcula o fatorial de um número.
  - Exemplo: `fatorial()` calcula o fatorial usando um loop `for`.

### **Matrizes e Listas**
- **Ordenação**:
  - Ordena listas em ordem crescente, decrescente ou alfabética.
  - Exemplo: `crece_ordem()` ordena uma lista de números em ordem crescente.
- **Pesquisa de Valores**:
  - Verifica se um valor está presente em uma lista e retorna sua posição.
  - Exemplo: `pesquisa_val()` pesquisa um valor em uma lista.
- **Filtragem de Dados**:
  - Filtra pessoas com base em idade ou sexo.
  - Exemplo: `somen_mulher()` lista apenas mulheres em uma lista de pessoas.

### **Pequenos Desafios**
- **Jogo da Velha**:
  - Implementa o clássico jogo da velha para dois jogadores.
  - Exemplo: `jogar()` inicia o jogo e gerencia as jogadas.
- **Cálculo de Tomadas Disponíveis**:
  - Calcula o número de tomadas livres em uma série de extensões.
  - Exemplo: `desafio_tomadas()` calcula tomadas disponíveis com base no número de extensões.
- **Pontuação em Basquete**:
  - Analisa a pontuação em uma série de jogos e identifica recordes.
  - Exemplo: `pontu_basquete()` calcula o melhor e o pior jogo, além de quantas vezes o recorde foi quebrado.

---

## **Logging e Monitoramento**
O projeto utiliza o módulo `logging` para registrar ações e erros. Os logs são salvos em um arquivo chamado `logging_program.log`, que contém informações como:
- Horário e data de cada ação.
- Mensagens de erro ou sucesso.
- Escolhas do usuário no menu interativo.

Exemplo de uso:
```python
import logging
logging.basicConfig(filename='logging_program.log', level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')
logging.info('Mensagem de log')
```

---

## **Como Contribuir**
1. Faça um fork do repositório.
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`).
3. Commit suas mudanças (`git commit -m 'Adicionando nova feature'`).
4. Push para a branch (`git push origin feature/nova-feature`).
5. Abra um Pull Request.

---

## **Executando o Projeto**
1. Clone o repositório:
   ```bash
   git clone https://github.com/quietbytesilence/exer_fabio.git
   ```
2. Navegue até o diretório do projeto:
   ```bash
   cd exer_fabio
   ```
3. Execute o programa principal:
   ```bash
   python Menu.py
   ```
4. Siga as instruções no menu interativo para selecionar e executar os exercícios.


