> **Como ler este arquivo (26/11/2026):** a linha logo abaixo de cada pergunta é a resposta
> do Pedro, sem alteração. O bloco **📎 Material** foi conferido no repositório pelo Claude:
> fatos com o arquivo de origem, para o Pedro reescrever a resposta **com as palavras dele**.
> O material não é a resposta. Não copie e cole para o Paulo.

---

Quais partes do sistema você desenvolveu e em quais utilizou auxílio de inteligência artificial ou códigos de terceiros? 
Desenvolvi do zero o middleware utilizando ajuda do Claude que é uma inteligencia artificial, nao utilizei codigo de terceiros

> **📎 Material — ATENÇÃO: a resposta acima tem dois erros de fato.**
> - **"Não utilizei código de terceiros" é falso.** O sistema depende de bibliotecas de
>   terceiros (`requirements.txt`): FastAPI 0.140.7, Uvicorn e Starlette (servidor/middleware);
>   scikit-learn 1.9.0 (Random Forest, TF-IDF, validação cruzada), pandas, numpy, scipy, joblib;
>   SHAP (explicabilidade); matplotlib (gráficos); requests (scripts de teste). Os dados também
>   são de terceiros: CSIC 2010 e os CSVs da demo.
> - **"Do zero" não bate com o histórico.** O código veio do projeto anterior (`C:\Dev\Tcc`),
>   feito com bastante assistência de IA, e foi reaproveitado e **auditado** neste repositório
>   (protocolo de auditoria em `CLAUDE.md`; o registro de cada peça está no `diario.md`).
>   Neste repositório, os scripts de medição de apoio (ex.: `medir_erros.py`, `comparar_modelos.py`,
>   `gerar_graficos.py`) foram escritos pelo Claude, e isso está escrito no cabeçalho deles.
> - **O que é seu:** as decisões que você auditou e consegue defender (o que entra no
>   `diario.md`), a escolha do escopo, a interpretação dos resultados e o texto do artigo.
> - **Antes de responder:** confira a regra da Unimar sobre uso de IA. A pergunta que guia
>   a sua resposta: *qual parte do código você explica sem abrir o arquivo?*
> - Não liste para o Paulo o que você não consegue explicar ao vivo. Ele vai pedir para você
>   abrir o código.


Qual a origem da base de dados de SQL Injection utilizada no modelo de demonstração? 
De um dataset chamado CSIC 2010 Web Application Attacks link: https://www.kaggle.com/datasets/ispangler/csic-2010-web-application-attacks/data

> **📎 Material — ATENÇÃO: a resposta acima responde sobre o modelo errado.**
> - O **CSIC 2010** (Kaggle, `ispangler`, o link acima) é a base do **modelo avaliado**, o do
>   artigo (`models/`), e não da demonstração.
> - O **modelo de demonstração** (`models/demo/`) foi treinado com outros dados
>   (`ingestao.py`, `carregar_dados_demo` em `treino_modelo.py:102`), 57.465 exemplos:
>   - SQLi: `datasets/SQL Injection/sqli.csv`, `sqliv2.csv`, `SQLiV3.csv`. **A origem desses três
>     está registrada como desconhecida** (`NECESSARIO.md:230`). Procure no histórico de
>     downloads do navegador e no projeto antigo antes de responder.
>   - XSS: `datasets/XSS/xss_dataset.csv`, **sintético**, gerado no projeto antigo a partir de
>     24 frases-modelo (`generate_xss.py`).
> - Se não achar a origem, a resposta honesta é que ela não foi rastreada e que, por isso,
>   **nenhum número do artigo vem do modelo da demo** (`README.md`, seção da demonstração).


imagem da matriz de confusão. Consigo te mandar chegando em casa (estao no meu pc)

> **📎 Material — pronto, pode mandar.**
> - Arquivo: `docs/medicoes/matriz_confusao.png`, gerada por `medir_erros.py`. Tabela em
>   `docs/medicoes/erros.md` §1.
> - Condições: probabilidades **out-of-fold** (cada requisição foi avaliada por um modelo que
>   não a viu no treino), limiar **0,65**, 32.808 requisições (18.620 normais e 14.188 anômalas).
>
> | Configuração | VN | FP | FN | VP |
> | :--- | ---: | ---: | ---: | ---: |
> | A) Só assinaturas | 18.620 | 0 | 10.874 | 3.314 |
> | B) Só modelo (0,65) | 18.436 | 184 | 5.756 | 8.432 |
> | C) União (o sistema) | 18.436 | 184 | 5.707 | 8.481 |
>
> - Confira antes de mandar: some cada linha. VN + FP tem que dar 18.620, e FN + VP tem que dar 14.188.
> - Mande junto as figuras `docs/medicoes/figuras/fig2_configuracoes.png` e
>   `fig1_recall_por_familia.png`: elas respondem o ponto 5 do e-mail dele.

exemplos de falsos positivos e falsos negativos, explicando tambem consigo te mandar chegando em casa (estao no meu pc)

> **📎 Material — os números estão prontos; os exemplos estão no seu PC.**
> - Resumo: `docs/medicoes/erros.md` (`medir_erros.py`). As requisições estão em
>   `datasets/CSIC2010/erros_exemplos.csv` (fora do Git, só no seu PC).
> - **Falsos positivos: 184** legítimas bloqueadas (0,99% de 18.620). Concentradas em páginas
>   com formulário: `autenticar.jsp` 124, `editar.jsp` 29, `registro.jsp` 22. Probabilidade
>   mediana 0,730 (o mínimo para bloquear é 0,65).
> - **Falsos negativos: 5.707** anômalas que passaram (40,2% de 14.188). **Todas são
>   tampering.** Nenhum SQLi (1.018), XSS (952), CRLF, SSI/comando ou caractere nulo passou.
>   Probabilidade mediana 0,360, bem abaixo do limiar.
> - Viés que você precisa citar: a família de cada ataque é atribuída por regex
>   (`ingestao_csic.classificar_familia_ataque`), não pelo rótulo original do CSIC.
> - **Sua parte:** abra o CSV e escolha 2 FP de `autenticar.jsp` e 2 FN de tampering. Para
>   cada um, responda: *o que esta requisição legítima tem de parecido com um ataque?* e *o que
>   neste ataque parece normal?* Essa explicação o Paulo pediu em palavras suas.


Por que  optou por utilizar um modelo diferente na demonstração ao vivo, em vez daquele treinado com o CSIC 2010?  Consigo te mandar chegando em casa (estao no meu pc) resposta meio complexa

> **📎 Material — os fatos estão aqui; o "porquê" é a resposta que você precisa dar.**
> - O fato medido: com o modelo do CSIC, os 4 casos legítimos em português do roteiro do
>   painel (ex.: "pedro.almeida", "joao.silva@email.com", um comentário) foram **bloqueados**
>   com p = 0,88 a 0,98. Com o modelo demo, os 26 casos do roteiro se comportam como esperado
>   (`verificar_roteiro.py`; `NECESSARIO.md` §3).
> - Os dois modelos:
>
> | | Modelo avaliado (artigo) | Modelo da demo |
> | :--- | :--- | :--- |
> | Pasta | `models/` | `models/demo/` |
> | Dados | CSIC 2010, 32.808 requisições | CSVs de SQLi + XSS sintético, 57.465 exemplos |
> | Limiar | 0,65 | 0,46 |
> | Números no artigo | todos | nenhum |
>
> - Não diga que o modelo demo foi "treinado em português". Isso já foi corrigido duas vezes
>   (`NECESSARIO.md:222`): ele aceita português porque viu texto legítimo **variado**.
> - O Paulo também pediu que você **mostre o modelo avaliado funcionando**: `python servidor.py`
>   e depois `python demo_csic.py` (resultado em `docs/medicoes/demo_csic.md`). Isso mostra o
>   mecanismo, não o desempenho, porque o modelo final viu essas requisições no treino.
> - Ainda sem resposta: os dois limiares foram escolhidos pelo mesmo critério?
>   (`escolher_limiar`, `treino_modelo.py:344`)
> - **A pergunta que destrava:** o modelo do CSIC aprendeu o que é "normal" em qual aplicação?
>   Se o normal dela é espanhol, o que acontece com uma entrada em português? Essa resposta
>   explica também por que uma assinatura não pega `precio=-85` e o modelo pega
>   (`NECESSARIO.md` §2, item 11).
