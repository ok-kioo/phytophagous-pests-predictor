# 🚀 Identification of Phytophagous Pests through Machine Learning

Um modelo de aprendizado de máquina (Machine Learning) desenvolvido em Python e Keras para a identificação automatizada de pragas agrícolas fitófagas.

## 📋 Sobre o projeto

Este projeto consiste em uma aplicação de Inteligência Artificial desenhada para detectar e classificar diferentes espécies de insetos e pragas que afetam plantações.

### Explicação simples

* **O que o projeto faz:** Analisa imagens e identifica qual praga fitófaga está presente utilizando um modelo de rede neural pré-treinado.
* **Para quem foi desenvolvido:** Agricultores, agrônomos, pesquisadores e entusiastas da tecnologia agrícola que precisam de auxílio no reconhecimento de infestações.
* **Qual problema resolve:** A identificação manual de pragas pode ser lenta e exigir conhecimento técnico especializado. O uso de visão computacional acelera e facilita esse diagnóstico.
* **Principais diferenciais:** Possui um modelo Keras (`keras_model.h5`) pronto para uso, classificando 8 categorias essenciais de pragas através de um script simples em Python.

## 🎯 Objetivos

* Classificar imagens de pragas agrícolas utilizando visão computacional e Machine Learning.
* Identificar 8 classes específicas de pragas:

  * Ácaro
  * Tripes
  * Cochonilha
  * Pulgão
  * Mosca-Branca
  * Lesmas
  * Formiga
  * Lagarta
* Disponibilizar uma interface simples baseada em script (`identificator.py`) para realização de predições.

## ✨ Funcionalidades

* ✅ Identificação automatizada de 8 tipos de pragas
* ✅ Modelo de classificação neural pré-treinado (`keras_model.h5`)
* ✅ Inferência por meio do script Python (`identificator.py`)
* ✅ Mapeamento estruturado de rótulos através do arquivo `labels.txt`


## 🛠️ Tecnologias utilizadas

### Inteligência Artificial e Back-end

* Python
* Keras
* TensorFlow

### Ferramentas

* Git

## 📦 Pré-requisitos

Antes de começar, certifique-se de possuir:

* Git
* Python 3.x
* TensorFlow/Keras instalados
* Bibliotecas para processamento de imagens

Verifique as versões instaladas:

```bash
git --version
python --version
```

## 🚀 Instalação

### 1. Clone o repositório

```bash
git clone https://github.com/usuario/Identification-of-phytophagous-pests-through-machine-learning.git
```

### 2. Entre na pasta do projeto

```bash
cd Identification-of-phytophagous-pests-through-machine-learning/Machine\ Learning
```

### 3. Instale as dependências

```bash
pip install tensorflow keras numpy pillow
```

### 4. Execute o projeto

```bash
python Identificador.py
```

## 📖 Como usar

Após instalar os pré-requisitos:

1. Execute o script `identificator.py`.
2. Informe ou configure a imagem que deseja analisar.
3. O modelo carregará automaticamente:

   * `keras_model.h5`
   * `labels.txt`
4. A imagem será processada e classificada em uma das categorias suportadas.

## 📁 Estrutura do projeto

```text
Identification-of-phytophagous-pests-through-machine-learning/
├── src/
│   ├── identificator.py
│   ├── keras_model.h5
│   └── labels.txt
├── Assets/
│   ├── Ácaro.jpg
│   ├── Cochonilha.jpg
│   ├── Formiga.jpg
│   ├── Lagarta.jpeg
│   ├── Lesmas.jpg
│   ├── Mosca-Branca.jpg
│   ├── Pulgão.jpg
│   └── Tripes.png
├── .gitignore
├── LICENSE
└── README.md
```

## 📄 Licença

Este projeto está licenciado sob a MIT License.
Consulte o arquivo `LICENSE` na raiz do projeto para obter informações completas sobre os termos de uso e distribuição.

## 🤝 Contribuindo

Contribuições são bem-vindas!

Antes de contribuir:

* siga o padrão descrito em `CONTRIBUTING.md`;
* utilize Conventional Commits;
* concorde com o licenciamento MIT para suas contribuições.

### Convenção de commits

Este projeto utiliza **Conventional Commits**.

### Licença das contribuições

Ao contribuir com este projeto, você concorda que suas contribuições serão disponibilizadas sob os termos da licença vigente do repositório.

## ⭐ Apoie o projeto

Se este projeto foi útil para você:

* ⭐ Dê uma estrela no repositório
* 🐛 Reporte problemas
* 💡 Sugira melhorias
* 🤝 Contribua com código
* 📢 Compartilhe o projeto

Obrigado pelo apoio! ❤️

## 📞 Suporte

Encontrou um problema?

Abra uma Issue contendo:

* Descrição do problema
* Passos para reproduzir
* Comportamento esperado
* Comportamento atual
* Logs ou mensagens de erro
* Sistema operacional utilizado
* Versão do projeto

## 📚 Documentação

A documentação do projeto está organizada nos seguintes recursos:

* README (documentação principal)
* LICENSE (licença do projeto)
