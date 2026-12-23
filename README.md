# Simulador de Aposentadoria/Abono Permanência para Servidores Públicos do Estado da Paraíba

Simulador de planejamento previdenciário para servidores públicos do Estado da Paraíba. O painel reúne dados funcionais, tempo de contribuição e remuneração para projetar o enquadramento, os proventos estimados e a situação perante a EC Estadual nº 46/2020 e a LC Estadual nº 161/2020. A ferramenta é independente, de planejamento, e não substitui a análise da PBPREV.

## Acesso

Versão publicada no GitHub Pages:

https://solucoessustentaveistjpb-alt.github.io/calculadora_pbprev/

O simulador abre no navegador, em computador, tablet ou celular. Também pode ser instalado como aplicativo (PWA) e usado offline depois do primeiro acesso com internet.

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
- **Manuais PBPREV**: link para os manuais de benefícios;
- modo claro e escuro;
- **Exportar JSON** e **Importar JSON**: cópia de segurança dos dados salvos no navegador;
- **Baixar index.html**: cópia local do painel com os campos preenchidos;
- **Limpar / Cache**: apaga os campos e reinicia o painel;
- **Sair**: volta à tela inicial.

## Dados, backup e uso offline

Os dados da simulação (nome, órgão, campos do formulário, tema claro ou escuro e resultado do cálculo) ficam somente neste navegador, em `localStorage`. Não há servidor de aplicação nem envio desses dados para a internet.

Para guardar uma cópia, use **Exportar JSON**. Para restaurar em outro momento ou no mesmo navegador, use **Importar JSON**. A chave de tema continua sendo `pbprev_theme`, para manter a preferência já salva.

O aplicativo registra um Service Worker (`sw.js`) que guarda o casco da aplicação. Depois da primeira visita online, o simulador pode ser aberto sem conexão. Recursos externos usados na primeira carga (estilos, ícones e leitura de ZIP) também ficam em cache quando o navegador permitir.

## Estrutura de arquivos

- `index.html`: interface, estilos e lógica do simulador
- `manifest.json`: manifesto do aplicativo instalável
- `sw.js`: Service Worker para uso offline
- `icons/`: ícones PNG do aplicativo
- `404.html`: retorno ao simulador quando o endereço não existe
- `README.md`: esta documentação
- `.nojekyll`: evita o processamento Jekyll no GitHub Pages
- `.github/workflows/static.yml`: publica o conteúdo estático no GitHub Pages

## Como atualizar

1. Altere os arquivos no repositório.
2. Abra um Pull Request para a branch `main`.
3. Depois que as alterações forem mescladas na `main`, o workflow do GitHub Pages publica a nova versão em https://solucoessustentaveistjpb-alt.github.io/calculadora_pbprev/.
4. Se o aplicativo já estiver instalado, feche e abra de novo para carregar o Service Worker atualizado.
