# Identification of Phytophagous Pests through Machine Learning

[![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)](https://github.com/ok-kioo/phytophagous-pests-predictor)
[![Licença](https://img.shields.io/badge/licença-MIT-green)](LICENSE)
[![Versão](https://img.shields.io/badge/versão-1.0.0-informational)](https://github.com/ok-kioo/phytophagous-pests-predictor/releases)
[![Contribuições](https://img.shields.io/badge/contribuições-abertas-brightgreen)](CONTRIBUTING.md)

Modelo de aprendizado de máquina desenvolvido em Python para identificar pragas agrícolas fitófagas a partir de imagens, webcam ou arquivos locais.

---

## Sobre

Este projeto utiliza visão computacional e uma rede neural pré-treinada em Keras para reconhecer diferentes espécies de insetos que podem afetar plantações.

Apresenta de forma objetiva:

- O que o projeto faz: analisa uma imagem ou captura da webcam e classifica a praga identificada.
- Para quem foi desenvolvido: agricultores, agrônomos, pesquisadores e profissionais da área agrícola.
- Qual problema busca solucionar: agiliza o reconhecimento inicial de infestações que normalmente exigem identificação manual especializada.
- Principal diferencial: disponibiliza um modelo pré-treinado e um script Python simples para execução local.

## Demonstração

A aplicação é executada localmente por meio da interface de terminal disponibilizada pelo script `identificator.py`.

O modelo processa imagens com resolução padronizada de 224 × 224 pixels e informa a classe prevista juntamente com o índice de confiança.

## Funcionalidades

- [x] Identificação automatizada de pragas por imagem;
- [x] Identificação em tempo real por webcam;
- [x] Classificação em oito categorias;
- [x] Modelo Keras pré-treinado;
- [x] Rótulos estruturados em arquivo de texto;
- [ ] Interface gráfica;
- [ ] Serviço web ou API;
- [ ] Persistência de resultados.

## Tecnologias

### Inteligência Artificial e processamento

- Python;
- TensorFlow;
- Keras;
- NumPy;
- Pillow;
- OpenCV.

### Ferramentas

- Git.

## Pré-requisitos

Antes de iniciar, certifique-se de que os seguintes recursos estejam disponíveis:

- [Git](https://git-scm.com/);
- [Python](https://www.python.org/) 3.x;
- Webcam, opcional, para classificação em tempo real.

Verifique as instalações:

```bash
git --version
python --version
```

## Instalação

### 1. Clone o repositório

```bash
git clone https://github.com/ok-kioo/phytophagous-pests-predictor.git
```

### 2. Acesse o diretório

```bash
cd phytophagous-pests-predictor
```

### 3. Instale as dependências

```bash
python -m pip install tensorflow keras numpy pillow opencv-python
```

### 4. Execute a aplicação

```bash
cd src
python identificator.py
```

No menu exibido, selecione:

- `1` para utilizar a webcam;
- `2` para selecionar uma imagem local;
- `0` para encerrar a aplicação.

## Pragas identificadas

O modelo suporta as seguintes oito classes:

- Ácaro;
- Tripes;
- Cochonilha;
- Pulgão;
- Mosca-Branca;
- Lesmas;
- Formiga;
- Lagarta.

## Estrutura do Projeto

```text
phytophagous-pests-predictor/
├── assets/
│   ├── Ácaro.jpg
│   ├── Cochonilha.jpg
│   ├── Formiga.jpg
│   ├── Lagarta.jpeg
│   ├── Lesmas.jpg
│   ├── Mosca-Branca.jpg
│   ├── Pulgão.jpg
│   └── Tripes.png
├── src/
│   ├── identificator.py
│   ├── keras_model.h5
│   └── labels.txt
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Testes

O projeto não possui atualmente uma suíte automatizada de testes. Recomenda-se validar a instalação por meio da execução local do script e pelas opções de webcam e arquivo.

## Contribuição

Contribuições são bem-vindas.

Antes de contribuir, consulte o arquivo [CONTRIBUTING.md](CONTRIBUTING.md) para conhecer o fluxo de branches, as regras de integração e o processo de Pull Request.

Este projeto utiliza [Conventional Commits](https://www.conventionalcommits.org/) para padronizar as mensagens de commit. Ao contribuir, você concorda que suas alterações serão distribuídas conforme a licença vigente neste repositório.

## Licença

Este projeto está licenciado sob os termos da [MIT License](LICENSE).

## Suporte

Encontrou um problema ou deseja sugerir uma melhoria?

Abra uma [Issue](https://github.com/ok-kioo/phytophagous-pests-predictor/issues) contendo:

- Descrição do problema;
- Etapas para reprodução;
- Comportamento esperado;
- Comportamento atual;
- Mensagens de erro ou logs relevantes;
- Sistema operacional e versão do Python utilizados.

## Contribuidores

<a href="https://github.com/ok-kioo">
  <img width="100" height="100" alt="Perfil de ok-kioo" src="https://github.com/ok-kioo.png">
</a>

<a href="https://github.com/eduardadamacena">
  <img width="100" height="100" alt="Perfil de eduardadamacena" src="https://avatars.githubusercontent.com/u/166278646?v=4">
</a>

---

<div align="center">

### Identification of Phytophagous Pests through Machine Learning

<p align="center">
  <a href="https://github.com/ok-kioo/phytophagous-pests-predictor">
    <img src="https://img.shields.io/badge/⭐-Favorite_o_projeto-yellow" alt="Star no projeto">
  </a>
</p>

</div>
