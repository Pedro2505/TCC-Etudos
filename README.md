# Detecção de Anomalias em Aplicações Web usando Machine Learning

**Autor:** Pedro Henrique Juliani · **Orientador:** Paulo Rogerio de Mello Cardoso · Unimar, 2026

WAF (*Web Application Firewall*) em duas camadas, como middleware Python (FastAPI):

1. **Camada 1 — assinaturas** (`assinaturas.py`): 24 expressões regulares nomeadas.
2. **Camada 2 — Random Forest** (`treino_modelo.py`, `extrator.py`): julga o que a camada 1
   deixou passar, com features heurísticas, TF-IDF de caracteres e contexto HTTP.

A camada de ML é **acrescentada** ao WAF de assinaturas e não o substitui. A pergunta medida
é: *dado um WAF de assinaturas, quanto de detecção a mais a camada de ML traz, e a que custo
de falso positivo?*

Base de avaliação: **HTTP DATASET CSIC 2010**, com 32.808 requisições em escopo (18.620 legítimas
e 14.188 anômalas).

---

## Como rodar

### 1. Requisitos

| Ferramenta | Versão | Para quê |
| :--- | :--- | :--- |
| Python | 3.11 | WAF, treino e medições |
| Node.js | 20.19 ou mais recente | só para o painel (`frontend/`) |

### 2. Instalação

```powershell
git clone https://github.com/Pedro2505/hybrid-waf-ml.git
cd hybrid-waf-ml

python -m venv venv
.\venv\Scripts\Activate.ps1        # Linux/macOS: source venv/bin/activate
pip install -r requirements.txt

cd frontend
npm install
cd ..
```

### 3. Dados e modelos

Os datasets e os modelos treinados (`.pkl`) **não estão no repositório**: os datasets por
restrição de redistribuição das fontes, e os modelos porque são regeráveis. Antes de rodar
qualquer coisa, coloque os dados nestas pastas:

```
datasets/
├── CSIC2010/            normalTrafficTraining.txt, normalTrafficTest.txt, anomalousTrafficTest.txt
├── SQL Injection/       CSVs de payloads de SQLi (só para o modelo de demonstração)
└── XSS/                 CSV de payloads de XSS (só para o modelo de demonstração)
```

Depois, gere os dois modelos:

```powershell
python ingestao_csic.py            # lê o CSIC, rotula famílias e deduplica -> datasets/CSIC2010/csic2010_processado.csv.gz
python treino_modelo.py            # modelo do artigo (CSIC 2010)          -> models/
python treino_modelo.py --demo     # modelo de demonstração (painel)       -> models/demo/
```

| Modelo | Pasta | Treinado com | Usado por |
| :--- | :--- | :--- | :--- |
| Do artigo | `models/` | CSIC 2010 | todas as medições e o `demo_csic.py` |
| De demonstração | `models/demo/` | payloads de SQLi e XSS | o painel |

O servidor escolhe o modelo pela variável `WAF_MODELO`: sem ela, carrega `models/`; com
`WAF_MODELO=demo`, carrega `models/demo/`. A rota `/api/waf/info` mostra qual está ativo.

### 4. Painel de demonstração

São dois terminais, ambos a partir da raiz do projeto:

```powershell
# terminal 1: API do WAF em http://127.0.0.1:8000
$env:WAF_MODELO='demo'; python servidor.py

# terminal 2: painel em http://localhost:5173
cd frontend; npm run dev
```

Em Linux/macOS, o terminal 1 fica `WAF_MODELO=demo python servidor.py`.

O painel tem duas abas:

- **Testar ao vivo**: envia valores para duas rotas vulneráveis de propósito (login e
  comentário) e mostra o caminho da requisição pelas camadas. Precisa da API no ar.
- **Resultados do modelo**: os números do modelo do CSIC, lidos de
  `frontend/public/resultados.json`. Funciona mesmo sem a API.

Para conferir, antes de apresentar, que os 26 exemplos prontos do painel dão o resultado
esperado (com a API no ar):

```powershell
python verificar_roteiro.py
```

> **Atenção: nenhum número do artigo vem do painel.** O modelo de demonstração foi treinado
> com datasets públicos de SQLi e com um dataset de XSS **sintético**, gerado no projeto antigo a
> partir de 24 frases-modelo. O modelo do CSIC conhece só o tráfego "normal" da loja espanhola
> do dataset e bloqueia entradas legítimas em português; por isso o painel, que é em português,
> usa o modelo de demonstração.

### 5. Demonstração com o modelo do artigo

```powershell
python servidor.py                 # terminal 1: carrega models/ (CSIC)
python demo_csic.py                # terminal 2: reenvia 6 requisições reais do CSIC por tipo
python demo_csic.py 20             #             ou 20 por tipo
```

O `demo_csic.py` manda requisições GET reais do CSIC (legítimas, SQLi, XSS e manipulação de
parâmetros) para o path original da loja: 403 significa que o WAF bloqueou e 404 que deixou
passar. **Mostra o mecanismo, não o desempenho:** o modelo de `models/` foi treinado com todas as
32.808 requisições, inclusive estas. O desempenho medido é o das probabilidades *out-of-fold*
(`docs/medicoes/avaliacao_hibrida.md`).

### 6. Reproduzir os números do artigo

Com os dados e o modelo do CSIC prontos (passo 3), rode na raiz, nesta ordem:

```powershell
python avaliacao_hibrida.py        # assinaturas x modelo x cascata, recall por família
python teste_falso_positivo.py     # falso positivo em tráfego legítimo (modelo de demonstração)
python teste_falso_positivo.py --csic   #   o mesmo, com o modelo do CSIC
python validar_familias.py         # validação manual da família atribuída
python medir_normalizacao.py       # normalização do treino x do servidor
python medir_erros.py              # matriz de confusão, FP e FN
python comparar_modelos.py         # comparação entre algoritmos (demora)
python explicacao.py               # explicabilidade (SHAP)

# com `python servidor.py` no ar em outro terminal:
python medir_latencia.py           # latência (300 requisições; aceita outro número como argumento)

# por último, porque leem os relatórios acima:
python gerar_graficos.py           # figuras do artigo -> docs/medicoes/figuras/
python exportar_painel.py          # números da aba de resultados -> frontend/public/resultados.json
```

Os relatórios vão para `docs/medicoes/`. A tabela abaixo diz qual script gera cada resultado.

---

## De onde vem cada número

Todo número do artigo sai de um script deste repositório:

| Resultado | Script | Saída |
| :--- | :--- | :--- |
| Composição do dataset (97.065 → 51.480 com payload → 32.808 após deduplicação) | `ingestao_csic.py` | log no console |
| Validação cruzada (StratifiedGroupKFold 5, agrupado por payload), ablação por bloco de features, limiar | `treino_modelo.py` | `models/model_metadata.json`, `docs/medicoes/curva_limiar.csv` |
| Camada 1 × camada 2 × união × cascata, matriz de concordância, recall por família | `avaliacao_hibrida.py` | `docs/medicoes/avaliacao_hibrida.md`, `recall_por_familia.csv` |
| Falso positivo em tráfego legítimo | `teste_falso_positivo.py` | `docs/medicoes/teste_falso_positivo*.md` |
| Latência por etapa e ponta a ponta | `medir_latencia.py` ¹ | `docs/medicoes/latencia.md` |
| Normalização do treino × do servidor | `medir_normalizacao.py` ¹ | `docs/medicoes/normalizacao_treino_vs_servidor.md` |
| Comparação entre algoritmos (objetivo 5) | `comparar_modelos.py` ² | `docs/medicoes/comparacao_modelos.md` |
| Matriz de confusão, falsos positivos e falsos negativos | `medir_erros.py` ¹ | `docs/medicoes/erros.md`, `matriz_confusao.png` |
| Validação manual da família atribuída | `validar_familias.py` | `docs/medicoes/validacao_familias.md` |
| Explicabilidade (SHAP) | `explicacao.py` | `docs/shap_explain_report.png` |
| Figuras do artigo (lê os relatórios acima) | `gerar_graficos.py` ² | `docs/medicoes/figuras/` |

¹ Scripts de medição de apoio escritos com assistente de IA (Claude). Eles não treinam
nem decidem nada, só medem. O cabeçalho de cada um declara isso.

² Escritos com assistente de IA (Claude) a pedido do autor, em 25/11/2026. O
`comparar_modelos.py` usa a mesma validação do `treino_modelo.py` e não grava modelo; o
`gerar_graficos.py` só lê os relatórios de `docs/medicoes/` e desenha as figuras.

## Estrutura

```
servidor.py            middleware FastAPI: normalização -> camada 1 -> camada 2
assinaturas.py         camada 1 (regras nomeadas)
extrator.py            features e caminho único de inferência
treino_modelo.py       treino e validação da camada 2
ingestao_csic.py       parser do CSIC 2010, rotulagem por família, deduplicação, grupos
ingestao.py            datasets do modelo de demonstração
avaliacao_hibrida.py   avaliação das duas camadas juntas
teste_falso_positivo.py, validar_familias.py, explicacao.py   medições complementares
medir_latencia.py, medir_normalizacao.py                      medições de apoio ¹
exportar_painel.py, verificar_roteiro.py                      apoio ao painel e à demo
frontend/              painel React (testar ao vivo, resultados)
models/                metadados dos modelos (os .pkl ficam fora do Git)
logs/                  saída de console das rodadas que geraram os números
docs/medicoes/         todas as medições geradas pelos scripts
```

Os scripts ficam na raiz de propósito: eles se importam entre si (`servidor.py` usa
`extrator.py` e `assinaturas.py`) e gravam em caminhos relativos (`models/`, `docs/medicoes/`).
Movê-los para uma subpasta exigiria mexer no código que gera os números do artigo.

## Limitações conhecidas

- **SQLi e XSS do CSIC são pegos 100% pelas assinaturas.** O ganho da camada de ML está nas
  anomalias sem assinatura (manipulação de parâmetros): de 4,0% para 49,6% de recall.
- **As famílias foram atribuídas por regex**, porque o CSIC rotula só normal/anômalo. Por isso,
  o recall das assinaturas por família é otimista por construção.
- **O middleware inspeciona só os valores da query string.** 22,3% dos ataques do CSIC estão
  no path, fora dessa superfície.
- **Treino e servidor normalizam o texto de formas diferentes.** No CSIC, isso não muda nenhuma
  decisão (0 de 32.808, ver `normalizacao_treino_vs_servidor.md`).
- **O modelo não generaliza para outra aplicação sem novo treino** (ver a seção da demonstração).
- **A latência foi medida com uma requisição por vez**, sem carga concorrente.

## Licença

Código sob a licença [MIT](LICENSE). A licença não cobre o HTTP DATASET CSIC 2010 nem os
datasets de terceiros do modelo de demonstração, que seguem os termos das respectivas fontes
e não são distribuídos aqui.
