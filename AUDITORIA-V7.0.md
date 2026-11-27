# Auditoria V7.0

## Escopo alterado
- `index.html`: navegação lateral agrupada em submenus.
- `js/app.js`: novas rotas de dashboard, filtros, agregações automáticas e menu rápido da apresentação.
- `css/style.css`: estilos dos submenus, cartões beta, gráficos e menu rápido.

## Preservado
- Estrutura de dados da V6.9.1.
- Importação de XLS/XLSX/CSV e normalização de datas do Teste previstos.
- Cálculos e módulos manuais existentes.
- Editor integrado e ordenação por arraste da Apresentação de Resultados.

## Conferências realizadas
- `node --check js/app.js` sem erros.
- Arquivos HTML, CSS, JS e JSON mantidos no pacote.
- Estrutura original de 8 grupos e 63 setores mantida no `data/dados.json` e no seed de apresentação.

## Pontos para validar com a planilha real
- Conferir totais mensais da Visão Geral Beta contra o relatório de referência.
- Conferir totais por superintendência do Consolidado Beta.
- Conferir percentuais do Painel Principal para intervalos e superintendências específicas.
- Confirmar comportamento visual em desktop e celular.

Os dashboards Beta são comparativos/experimentais; não substituem ainda os painéis manuais oficiais.
