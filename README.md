# Mercado financeiro artificial

Simulador de um mercado artificial de ações com agentes fundamentalistas,
chartistas e de ruído. O projeto usa Python e o MercadoLab como motor de
negociação.

## Requisitos

- Python 3.11 ou superior.

## Instalação

No PowerShell, execute:

```powershell
git clone https://github.com/fragahugo1/abm-mercado-financeiro.git
cd abm-mercado-financeiro
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e .
```

## Executar a simulação

Informe `--p` como a porcentagem inteira de agentes fundamentalistas e
`--p-ruido` como a porcentagem inteira de agentes de ruído. Os chartistas
completam a população restante. Por exemplo, para uma população de 120 agentes
com 36% de fundamentalistas e 36% de agentes de ruído:

```powershell
abm-mercado-financeiro --p 36 --p-ruido 36
```

As duas opções são obrigatórias. `--p` aceita valores inteiros de 1 a 99;
`--p-ruido`, de 0 a 99. A aplicação arredonda as quantidades de
fundamentalistas e agentes de ruído para números inteiros e atribui o restante
aos chartistas. A composição precisa resultar em pelo menos um agente
chartista.

## Configuração padrão

Os parâmetros ajustáveis estão nas constantes de
[main.py](src/abm_mercado_financeiro/main.py). A execução padrão usa:

- 120 agentes e 250 ticks;
- preço inicial de R$ 100,00, tick size de R$ 0,01 e formação do preço de
  referência pelo ponto médio;
- saldo inicial entre R$ 8.000 e R$ 12.000 e entre 5 e 20 ações por agente;
- ordens com validade de 1 tick e quantidade máxima de 5 ações;
- recursos sem restrição: permite caixa negativo e venda a descoberto;
- sementes 30 para a população e 50 para a dinâmica da simulação.

Parâmetros dos agentes:

- **Fundamentalistas:** valor fundamental entre R$ 94 e R$ 114, tolerância de
  R$ 20, ajuste de preço de 10% da diferença e incremento de quantidade a cada
  R$ 48,80 de diferença.
- **Chartistas:** janela entre 5 e 20 ticks; sensibilidades de 0,50, 1,00 ou
  1,50; probabilidades iniciais de 0,50, 0,75 ou 1,00; probabilidades de
  reversão de 0,25, 0,50 ou 0,75; ajuste limitado a 5% do preço atual.
- **Agentes de ruído:** lados de compra e venda equiprováveis, variação de
  preço de até 10% em torno do preço atual e quantidade pretendida de 2 ações.

Somente os percentuais de fundamentalistas e de agentes de ruído são informados
pela linha de comando. Para alterar outros parâmetros ou as sementes, edite as
constantes em `main.py`.

## Saídas

Ao final da execução, a aplicação apresenta no terminal:

- a quantidade e o percentual de agentes de cada tipo;
- o preço inicial e os preços registrados ao final de cada tick;
- a variação absoluta entre preços consecutivos;
- a média, a variância populacional, a assimetria e a curtose dos
  log-retornos.

Com 250 ticks, são apresentados 251 preços (incluindo o inicial) e 250
variações. A curtose exibida é o quarto momento central padronizado, sem
subtrair 3; portanto, vale 3 para uma distribuição normal. Se a variância dos
retornos for zero, assimetria e curtose são exibidas como indefinidas.

O único gráfico exibido é a trajetória do preço do ativo ao longo dos ticks.
Ele é aberto ao final da simulação e não é salvo automaticamente como arquivo.
Não são gerados gráficos dos retornos ou das estatísticas.

## Testes

Para instalar as dependências de desenvolvimento e executar os testes:

```powershell
python -m pip install -e ".[dev]"
python -m pytest
```
