# 🌡️ Monitor de Temperatura com Python e NumPy

## 📖 Sobre o projeto

Este projeto foi desenvolvido em **Python** utilizando a biblioteca **NumPy** para simular um sistema simples de monitoramento de temperatura.

O programa permite registrar leituras de temperatura, calcular estatísticas básicas e verificar se os valores estão dentro de uma faixa considerada segura.

Este exemplo demonstra conceitos importantes da programação orientada a objetos (POO), manipulação de listas e análise de dados utilizando Python.

---

## 🚀 Tecnologias utilizadas

* Python 3
* NumPy

---

## 📂 Estrutura do projeto

```text
📦 monitor-temperatura
 ┣ 📜 monitor_temperatura.py
 ┗ 📜 README.md
```

---

## ⚙️ Funcionalidades

* Registrar novas leituras de temperatura.
* Calcular:

  * Temperatura máxima
  * Temperatura mínima
  * Temperatura média
* Identificar temperaturas fora da faixa segura.
* Exibir mensagens de alerta para valores críticos.

---

## 📊 Faixa de segurança

O sistema considera como temperatura segura os valores entre:

* **20°C**
* **80°C**

Qualquer valor abaixo de **20°C** ou acima de **80°C** gera um alerta.

---

## 🧠 Conceitos aplicados

Este projeto utiliza diversos conceitos fundamentais da programação em Python:

* Classes e Objetos
* Métodos
* Construtor (`__init__`)
* Listas
* Laços de repetição (`for`)
* Estruturas condicionais (`if`)
* Dicionários
* Biblioteca NumPy
* Cálculo de estatísticas

---

## ▶️ Como executar

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/monitor-temperatura.git
```

### 2. Acesse a pasta

```bash
cd monitor-temperatura
```

### 3. Instale a dependência

```bash
pip install numpy
```

### 4. Execute o programa

```bash
python monitor_temperatura.py
```

---

## 💻 Exemplo de execução

```text
Nova leitura registrada: 15 °C
Nova leitura registrada: 30 °C
Nova leitura registrada: 90 °C
Nova leitura registrada: 45 °C
Nova leitura registrada: 70 °C

📊 Estatísticas das temperaturas registradas:
Temperatura Máxima: 90 °C
Temperatura Mínima: 15 °C
Temperatura Média: 50.00 °C

🔍 Verificando segurança das temperaturas:
‼️ Alerta: Temperatura fora do limite seguro detectada: 15 °C
‼️ Alerta: Temperatura fora do limite seguro detectada: 90 °C
```

---

## 📈 Possíveis melhorias

* Ler temperaturas a partir de um arquivo CSV.
* Gerar gráficos utilizando Matplotlib.
* Salvar histórico das leituras.
* Exportar relatórios em PDF.
* Criar interface gráfica com Tkinter.
* Desenvolver uma API utilizando Flask ou FastAPI.
* Monitorar dados em tempo real utilizando sensores.

---

## 📚 Objetivo educacional

Este projeto tem como objetivo praticar:

* Programação Orientada a Objetos (POO)
* Manipulação de dados em Python
* Estatística básica com NumPy
* Boas práticas de organização de código
* Desenvolvimento de aplicações simples para Ciência de Dados

---

## 👩‍💻 Autora

**Fernanda Cidade**

Projeto desenvolvido para fins de estudo e prática em **Python para Data Science**.
