# Santander Dev Week 2023 - ETL com IA Generativa 🚀

Este projeto é um desafio de **Engenharia de Dados** proposto durante o Santander Dev Week. O objetivo é construir um pipeline ETL (Extract, Transform, Load) para marketing bancário personalizado.

## 🛠️ Tecnologias Utilizadas
* **Python** (Linguagem Principal)
* **Pandas** (Manipulação de Dados)
* **Google Gemini API** (IA Generativa para criação de mensagens)
* **Google Colab** (Ambiente de Desenvolvimento)

## 📋 O Projeto
O pipeline segue três passos:
1.  **Extract:** Leitura de uma lista de IDs de usuários (simulada ou via API).
2.  **Transform:** Uso da IA do Google (Gemini) para gerar mensagens de investimento personalizadas para cada usuário. No meu caso, utilizei uma persona temática (Universo Ninja 🍥).
3.  **Load:** Salvamento dos dados enriquecidos em um arquivo JSON local (simulando o envio para uma API).

## 🚀 Como Executar
1.  Clone o repositório.
2.  Abra o arquivo `.ipynb` no Google Colab.
3.  Adicione sua API Key do Google nos "Segredos" do Colab com o nome `GOOGLE_API_KEY`.
4.  Execute as células.

---
*Projeto desenvolvido por [Seu Nome]*
