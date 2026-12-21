# Painel de Planejamento Previdenciário – PBPREV (Estado da Paraíba)

Simulador de aposentadoria e abono de permanência para servidores públicos do Estado da Paraíba. O painel reúne dados funcionais, tempo de contribuição e remuneração para projetar o enquadramento, os proventos estimados e a situação perante a EC Estadual nº 46/2020 e a LC Estadual nº 161/2020. A ferramenta é de planejamento e não substitui a análise da PBPREV.

## Acesso

Versão publicada no GitHub Pages:

https://solucoessustentaveistjpb-alt.github.io/calculadora_pbprev/

O painel abre no navegador. Não há instalação nem servidor de aplicação.

## Como usar

1. Na tela inicial, informe o nome e o órgão de origem e acesse o painel.
2. Preencha gênero, modalidade de aposentadoria ou benefício, data de nascimento e data de ingresso no Estado.
3. Informe o tempo de contribuição anterior (RGPS ou outros) e o tempo de serviço público no Estado. A data de ingresso sugere automaticamente os anos e meses de serviço estadual.
4. Se quiser, informe a remuneração bruta atual ou anexe ficha financeira em PDF ou arquivo ZIP de contracheques.
5. Clique em **Calcular Projeção Previdenciária PBPREV**.

### Modalidades disponíveis

- Voluntária geral
- Professor(a) da rede estadual
- Policial civil, agente penitenciário ou socioeducativo
- Especial (insalubre / exposição nociva)
- Militar: reserva remunerada ou reforma
- Incapacidade permanente
- Compulsória (75 anos)
- Pensão por morte
- Pensão para filho maior inválido
- Revisão de aposentadoria ou pensão

### Resultados e recursos

Depois do cálculo, o painel mostra:

- regime aplicável, conforme a data de ingresso;
- situação do abono de permanência;
- tempo restante e previsão de aposentadoria;
- relatório com situação atual, projeção de proventos, contribuição de 14% e regras aplicáveis;
- alertas normativos.

Também estão disponíveis:

- **Conhecimento**: resumo da reforma previdenciária estadual;
- **Parecer Detalhado & Requerimento**: análise e, quando o cálculo indicar elegibilidade, minuta de requerimento de abono de permanência, com impressão/PDF e cópia do texto;
- **Imprimir Tela**: relatório para impressão;
- **Manuais PBPREV**: link para os manuais oficiais de benefícios;
- modo claro e escuro;
- **Limpar / Cache**: apaga os campos e reinicia o painel;
- **Sair**: volta à tela inicial.

## Dados, backup e cópia local

Os dados da simulação (nome, órgão, campos do formulário e resultado do cálculo) ficam na memória da página enquanto ela está aberta. Não há banco de dados nem IndexedDB.

O navegador usa `localStorage` para lembrar o tema claro ou escuro (`pbprev_theme`).

Para guardar uma cópia, use **Baixar index.html**. O arquivo baixado inclui os campos preenchidos e o estado do cálculo e pode ser aberto de novo no navegador. Não há exportação nem importação em arquivo JSON.

## Estrutura de arquivos

- `index.html`: interface, estilos e lógica do simulador
- `README.md`: esta documentação
- `.nojekyll`: evita o processamento Jekyll no GitHub Pages
- `.github/workflows/static.yml`: publica o conteúdo estático no GitHub Pages

## Como atualizar

1. Altere os arquivos no repositório.
2. Abra um Pull Request para a branch `main`.
3. Depois que as alterações forem mescladas na `main`, o workflow do GitHub Pages publica a nova versão em https://solucoessustentaveistjpb-alt.github.io/calculadora_pbprev/.
