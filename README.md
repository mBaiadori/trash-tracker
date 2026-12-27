# Escala Rotativa

Aplicação estática simples para gerar e imprimir escalas rotativas por período.

- **100% local**: todos os dados (título, data inicial, intervalo, critério de encerramento e nomes) ficam salvos apenas no navegador (`localStorage`).
- **Dois jeitos simples de encerrar**:
  - **Vezes por pessoa** (padrão): garante turnos iguais e calcula a data final automaticamente, com atalho de 1 clique para preencher ou ajustar a 1 folha (até 48 linhas).
  - **Data final**: você define diretamente até quando a escala vai.
- **Sem build nem dependências**: basta abrir `index.html` no navegador ou publicar diretamente via GitHub Pages.
- **Pronta para impressão**: botão "Imprimir folha" oculta os controles e o resumo, imprimindo apenas a folha em preto e branco (`#000` e `#fff`) com 2 colunas equilibradas e densidade adaptativa para caber em 1 página inclusive no Safari/AirPrint do iPhone.
