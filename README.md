# Projeto de Aprendizado de Máquina: Classificação e Regressão

Segundo trabalho prático da disciplina de Ciência de Dados com o objetivo de aplicar os conhecimentos adquiridos sobre aprendizado de máquina supervisionado, desenvolvedo soluções para problemas reais de classificação e regressão.

Alunos:

Adriana Raffaella dos Santos Fonseca
Henrique da Silva Furtado


## Bases de dados

| Experimento | Base | Fonte |
|-------------|------|-------|
| Classificação | Heart Disease (Cleveland) | [UCI - id 45](https://archive.ics.uci.edu/dataset/45/heart+disease) |
| Regressão | Concrete Compressive Strength | [UCI - id 165](https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength) |

As bases são baixadas automaticamente pelo notebook através da biblioteca `ucimlrepo`, por isso é necessário estar conectado à internet durante a execução.

## Como iniciar o notebook

Requer Python 3.13 ou superior.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

No Windows, a ativação do ambiente virtual é feita com:

```bash
.venv\Scripts\activate
```

Em seguida, abra o arquivo `machine_learning.ipynb` no VS Code (extensão Jupyter), selecione o kernel do `.venv` e execute todas as células em ordem (**Run All**). Para executar pelo navegador, instale o Jupyter com `pip install notebook` e rode `jupyter notebook`.

_obs: Inicialização foi feito por meio do Linux._
