# Painel do WAF

Interface em React + Vite para demonstrar o WAF em duas camadas. Tem duas abas:

- **Testar ao vivo**: envia valores para as duas rotas vulneráveis de propósito (login, que
  monta uma query SQL, e comentário, que devolve HTML) e mostra o caminho da requisição:
  normalização, camada de assinaturas, camada de Machine Learning e o veredito final.
- **Resultados do modelo**: os números do modelo treinado no CSIC 2010, lidos de
  `public/resultados.json` (gerado por `exportar_painel.py`). Cada bloco mostra o script de
  onde o número veio.

## Como rodar

O servidor precisa estar no ar antes (na raiz do projeto):

```powershell
$env:WAF_MODELO='demo'; python servidor.py
```

Depois, nesta pasta:

```powershell
npm install
npm run dev      # http://localhost:5173
```

O painel usa o **modelo de demonstração**, não o do CSIC 2010. O cabeçalho mostra qual modelo
está carregado. Detalhes no [README da raiz](../README.md).

## Estrutura

```
src/App.jsx                 abas e envio das requisições
src/components/Console.jsx  campo livre e exemplos prontos
src/components/Pipeline.jsx caminho da requisição pelas camadas
src/components/Historico.jsx placar e histórico da sessão
src/components/Resultados.jsx aba de resultados
src/lib/baterias.js         exemplos prontos e o resultado esperado de cada um
src/lib/waf.js              chamadas à API do servidor
```
