# O’Belisco · Sistema de Pedidos

Protótipo do sistema web de controle de pedidos para lanchonetes (projeto de TCC), desenvolvido em parceria com a lanchonete O’Belisco, em Campo Limpo Paulista.

A tela é dividida em duas partes que trabalham juntas:

- **Aplicativo do garçom (celular):** abre comandas por mesa, escolhe itens do cardápio, envia pedidos, consulta estoque e acompanha a previsão de entrega.
- **Painel da equipe (cozinha e bar):** mostra os pedidos por mesa, calcula o tempo pelo item mais demorado, escalona o início dos itens e sinaliza atrasos.

## Principais funcionalidades

- Comanda por mesa com a opção **Cozinha/Bar** (sincroniza pratos e bebidas ou mantém os setores separados)
- Tempo da comanda definido pelo item de maior tempo de preparo
- Início escalonado dos itens, com o botão **Iniciar agora** (a contagem só começa no clique)
- Status por cor: aguarde, no tempo, atenção, prioridade e atrasado
- Recálculo da previsão de entrega quando há atraso
- Botão **Concluído** quando falta 1 minuto
- Horário de Brasília com horas, minutos e segundos
- Controle de estoque e exclusão de comanda com confirmação

## Como executar

Não precisa instalar nada. Baixe o repositório e abra o arquivo `index.html` no navegador.

Os dados ficam apenas na memória da página: ao recarregar, a demonstração reinicia. O seletor **Demo** no painel acelera o relógio (1×, 10× ou 30×).

## Como publicar no GitHub Pages

1. No repositório, vá em **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)` e clique em **Save**.
4. Em alguns minutos o site fica em `https://SEU_USUARIO.github.io/NOME_DO_REPOSITORIO/`.

## Tecnologias

- Protótipo: HTML, CSS e JavaScript (arquivo único)
- Previsto para a versão completa: PHP e MySQL

## Próximos passos

- Back-end em PHP com banco de dados MySQL (comandas, pedidos, itens, produtos e estoque)
- Cadastro de produtos
- Atualização em tempo real entre aplicativo e painel
