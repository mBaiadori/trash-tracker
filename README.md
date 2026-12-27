# Escala Rotativa

Aplicação estática simples para gerar e imprimir escalas rotativas por período.

- **100% local**: todos os dados (título, data inicial, intervalo, critério de encerramento e nomes) ficam salvos apenas no navegador (`localStorage`).
- **Dois jeitos simples de encerrar**:
  - **Vezes por pessoa** (padrão): garante turnos iguais, mantém a data final visível e inativa (`Auto`) com o valor calculado e oferece atalho de 1 clique para preencher ou ajustar a 1 folha.
  - **Data final**: oculta as vezes por pessoa e libera a edição direta de até quando a escala vai.
- **1 ou 2 colunas na folha**: escolha entre **1 coluna** (até 24 linhas por folha) ou **2 colunas** (até 48 linhas por folha), ajustando automaticamente o cálculo de páginas e o atalho de 1 folha.
- **Sem build nem dependências**: basta abrir `index.html` no navegador ou publicar diretamente via GitHub Pages.
- **Pronta para impressão**: botão "Imprimir folha" oculta os controles e o resumo, imprimindo apenas a folha em preto e branco (`#000` e `#fff`) com densidade adaptativa para caber em 1 página inclusive no Safari/AirPrint do iPhone.
