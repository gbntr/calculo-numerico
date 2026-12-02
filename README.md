# Cálculo Numérico — Repositório do Guilherme (UNIFESP SJC)

Repositório pessoal de **Guilherme Bento Ramos** (RA: `185226`) dedicado à Unidade Curricular de **Cálculo Numérico**, cursada na **Universidade Federal de São Paulo (UNIFESP) — Campus São José dos Campos (ICT)**, sob orientação da **Profª. Raquel J. Lobosco**.

> **Nota sobre autoria:** As atividades práticas e investigativas em [`atividades/`](atividades/) e os exercícios resolvidos das aulas em [`aulas/`](aulas/) foram desenvolvidos em dupla com **Breno Porto Pinheiro do Prado** (RA: `185196`) — e, em duas entregas (`atv_3` e `atv_interpolacao`), também com **Lorenzo Faria Girardi** (RA: `188195`), conforme registrado em cada notebook.
---

## Estrutura do Repositório

```text
calculo-numerico/
├── README.md                          # Visão geral e navegação do repositório
├── atividades/                        # Atividades práticas e investigativas entregues na disciplina
│   ├── README.md
│   ├── atv_1/                         # Erros numéricos, precisão e Hagen–Poiseuille
│   ├── atv_2/                         # Estabilidade numérica e overflow (Couette / FTCS)
│   ├── atv_3/                         # Zeros de funções: Bisseção, Newton e Secante (+ GIFs)
│   ├── atv_5/                         # Sistemas lineares e Eliminação de Gauss
│   ├── atv_gauss/                     # Método iterativo de Gauss-Seidel
│   ├── atv_interpolacao/              # Atividade explanatória de Interpolação Polinomial
│   └── atc_interpolacao_erros/        # Tarefa investigativa de erros em Interpolação e Splines
├── aulas/                             # Notebooks das aulas com os exercícios de final de aula resolvidos
│   └── README.md
├── literatura/                        # Minha Literatura Matemática + PDF de referência
│   ├── README.md
│   ├── minha_literatura_matematica.md
│   └── Oeuvres_de_Fermat_Tome1_1891.pdf
└── materiais/                         # Materiais de apoio para estudo e consultas rápidas
    ├── README.md
    ├── stencil_python_guilherme_CN.md
    └── stencil_python_guilherme_CN.pdf
```

---

## Navegação Rápida

| Pasta | Conteúdo |
| :--- | :--- |
| [atividades/](atividades/README.md) | Todas as 7 atividades avaliativas da disciplina, cada uma com notebook executável (link direto para o Google Colab), enunciado/anexos e `README.md` detalhado. |
| [aulas/](aulas/README.md) | Notebooks das aulas da disciplina com todos os exercícios de final de aula resolvidos e executados em Python. |
| [literatura/](literatura/README.md) | Atividade individual [minha_literatura_matematica.md](literatura/minha_literatura_matematica.md) (baseada em *Elementos de Aritmética*, de Abramo Hefez, com poema autoral e foco em Pierre de Fermat, aritmética e Cálculo Numérico) acompanhada de [Oeuvres_de_Fermat_Tome1_1891.pdf](literatura/Oeuvres_de_Fermat_Tome1_1891.pdf) em domínio público. |
| [materiais/](materiais/README.md) | Guia rápido ([stencil_python_guilherme_CN.pdf](materiais/stencil_python_guilherme_CN.pdf) e fonte [stencil_python_guilherme_CN.md](materiais/stencil_python_guilherme_CN.md)) em 1 página, duas colunas e visual Markdown com Python, NumPy, Matplotlib e snippets dos métodos de Cálculo Numérico. |

---

## Como Executar os Notebooks

Os notebooks podem ser abertos diretamente no **Google Colab** (pelos badges em cada `README.md`) ou executados localmente com Python 3:

```bash
pip install numpy pandas matplotlib scipy pillow imageio jupyter
jupyter notebook
```
