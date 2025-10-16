# Documento de Visão Geral -- SImuCopa-v1.md

**Nome do Projeto**: SimuCopa
**Versão**: 1.0 (MVP -- Simulação Estatística)
**Tipo**: SPA (Single Page Application)
**Domínio**: Simulação e Previsão Esportiva

## 1. Propósito

SimuCopa é um simulador interativo de Copas do Mundo da FIFA. O objetivo é reproduzir de forma realista e visual o andamento de um torneio completo — desde a fase de grupos até a final — com resultados gerados estatisticamente.
Com o tempo, o sistema aprenderá com os dados acumulados de várias simulações, evoluindo para um modelo de previsão por machine learning.

## 2. Visão

Criar uma plataforma viva, capaz de simular, aprender e evoluir, tornando-se o primeiro sistema de “memória competitiva” do futebol — onde cada Copa simulada influencia o futuro desempenho das seleções.
Queremos que o usuário sinta que está observando um universo paralelo do futebol, coerente, dinâmico e estatisticamente fundamentado.

## 3. Estrutura do MVP

- **Simulação Estatística**:
  Cada partida gera resultados baseados em médias de força, histórico, ranking e aleatoriedade controlada.
- **Resultados Fixos**:
  Uma vez simulada, a partida é definitiva — criando uma “história” persistente.
- **Interface Dinâmica (SPA)**:
  - **Header**: Exibe logo da Copa, país sede
  - **Main**: Mostra fase atual
  - **Abas de Navegação**: Permitem explorar partidas passadas ou ver os classificados futuros.
- **Mock Data (MVP)**:
  Dados de seleções, partidas e grupos serão mockados, mas com estrutura idêntica à futura integração com banco de dados.

## 4. Roadmap Evolutivo

1. MVP: Simulação estatística com dados mockados.
2. Versão 2: Persistência real (MongoDB ou PostgreSQL).
3. Versão 3: Introdução de aprendizado (machine learning) baseado em dados de simulações passadas.
4. Versão 4: Painéis estatísticos e ranking histórico dinâmico.
5. Versão 5: Sistema de “universos paralelos” — comparação entre linhas do tempo de diferentes Copas simuladas.

## 5. Tecnologias

- **Frontend**: React (Vite), TailwindCSS, Zustand/Redux para estado.
- **Backend**: Node.js + Express.
- **Futuro Banco**: MongoDB ou PostgreSQL.
- **Machine Learning**: TensorFlow.js/PyTorch via API.
