# Desafio de Mobilidade de Cidades Quânticas

**Equipe Os Sabidos:** Guilherme Komatsu, Leonardo Canalez, Lucas A. Ferreira, Luiz Gustavo S. Vieira e Selliny A. Sampaio.

---

## 📋 Resumo do Projeto
Este repositório contém a solução para o problema de roteamento logístico (TSP) estruturado como um QUBO multiobjetivo. O projeto foi executado integralmente na plataforma de programação quântica Ket. O objetivo do algoritmo desenvolvido é otimizar rotas urbanas, equilibrando de forma eficiente o *trade-off* entre a minimização das emissões de $CO_2$ e o tempo de viagem.

## ⚙️ Arquitetura e Metodologia
A nossa abordagem foca em preservar as restrições logísticas fisicamente no circuito quântico, evitando o problema clássico de *barren plateaus* causado por penalidades algébricas excessivas.

* **Algoritmo:** Utilização do algoritmo híbrido QAOA (Quantum Approximate Optimization Algorithm) em conjunto com o otimizador clássico COBYLA.
* **Profundidade:** O circuito quântico operou com uma profundidade de 6 camadas (p=6).
* **Inicialização Inteligente:** Utilizou-se o Estado-W para os alvos de entrega.
* **Ancoragem:** O Hub Logístico foi ancorado fisicamente no último tempo (t=3) através da aplicação de uma porta Pauli-X.
* **Mixer Quântico:** A evolução paramétrica ocorreu por meio de um Hamiltoniano de mistura XY (XY-Mixer).
* **Preservação:** O XY-Mixer conservou o peso de Hamming, garantindo o respeito à regra logística de "One-Hot" (uma localidade por tempo) e mantendo a busca apenas no subespaço de rotas válidas.

## 🚀 Resultados Obtidos
* A redução espacial do circuito resultou em uma convergência precisa para o mínimo global na simulação livre de ruído.
* Priorizando o cenário de sustentabilidade corporativa, o QAOA identificou a seguinte rota ótima: **Hub ➔ Local 1 ➔ Local 2 ➔ Local 3 ➔ Hub**.
* O custo total dessa rota validada foi de **45 kg de CO2** e **70 minutos** de tempo de percurso.

## 📁 Estrutura do Repositório
* 💻 **`desafio_haquantum.ipynb`**: Código-fonte em Python/Jupyter Notebook com a implementação completa do circuito QAOA, matrizes de custo e a plotagem da tabela de roteamento final.
* 📄 **`relatorio_haquantum.pdf`**: Relatório técnico com o detalhamento da modelagem matemática, decisões de negócio na calibragem dos pesos e uma análise crítica sobre as limitações e a escalabilidade em hardwares NISQ reais.
* 🎓 **`A Hybrid QAOA Approach for the Traveling Salesperson Problem using the Ket Platform.pdf`**: Artigo expandido submetido ao Congresso Brasileiro de Ciências e Tecnologias Quânticas (CBCTQ 2026), focando na fundamentação teórica e na eficiência da redução espacial do circuito híbrido.
