# Escala Rotativa

Aplicação estática simples para gerar e imprimir escalas rotativas por período.

- **100% local**: todos os dados (título, modo, período, intervalo e nomes) ficam salvos apenas no navegador (`localStorage`).
- **Modos de distribuição**:
  - **Automático**: ajusta a data final para preencher 1 folha (até 48 linhas) com o mesmo número de vezes por pessoa.
  - **Entre datas**: ajusta o intervalo em dias para caber em 1 folha entre as datas informadas, encerrando no último ciclo completo igual.
  - **Por pessoa**: permite escolher exatamente quantas vezes cada pessoa participa (calcula a data final e, se passar de 1 folha, oferece ajuste rápido para o máximo que cabe em 1 folha mantendo igualdade).
  - **Manual**: controle livre de datas e intervalo (pode gerar múltiplas folhas).
- **Sem build nem dependências**: basta abrir `index.html` no navegador ou publicar diretamente via GitHub Pages.
- **Pronta para impressão**: botão "Imprimir folha" oculta os controles e o resumo de repetições, imprimindo apenas a folha em preto e branco (`#000` e `#fff`) com 2 colunas equilibradas e densidade adaptativa para caber em 1 página inclusive no Safari/AirPrint do iPhone.
