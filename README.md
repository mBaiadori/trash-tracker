# Escala Rotativa

Aplicação estática simples para gerar e imprimir escalas rotativas por período.

- **100% local**: todos os dados (título, modo, período, intervalo e nomes) ficam salvos apenas no navegador (`localStorage`).
- **Distribuição automática em 1 folha**: além do modo manual, permite ajustar automaticamente a data final (para preencher até 48 linhas com o mesmo número de vezes por pessoa) ou o intervalo de dias entre as datas escolhidas (encerrando no último ciclo completo).
- **Sem build nem dependências**: basta abrir `index.html` no navegador ou publicar diretamente via GitHub Pages.
- **Pronta para impressão**: botão "Imprimir folha" oculta os controles e o resumo de repetições, imprimindo apenas a folha em preto e branco (`#000` e `#fff`) com 2 colunas equilibradas (nome, data curta + dia da semana e caixa de marcação).
