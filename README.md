# Escala Rotativa

Aplicação estática simples para gerar e imprimir escalas rotativas por período.

- **100% local**: todos os dados (título, data inicial, intervalo, critério de encerramento e nomes) ficam salvos apenas no navegador (`localStorage`).
- **Dois jeitos simples de encerrar**:
  - **Vezes por pessoa** (padrão): garante turnos iguais e mantém a data final visível e inativa (`Auto`) com o valor calculado.
  - **Data final**: oculta as vezes por pessoa e libera a edição direta de até quando a escala vai.
- **1 ou 2 colunas na folha**: escolha entre **1 coluna** ou **2 colunas**, com paginação automática feita pelo navegador e margens mínimas (`4mm`).
- **Sem build nem dependências**: basta abrir `index.html` no navegador ou publicar diretamente via GitHub Pages.
- **Pronta para impressão**: botão "Imprimir folha" oculta os controles e o resumo, imprimindo apenas a folha em preto e branco (`#000` e `#fff`) com margens mínimas.
