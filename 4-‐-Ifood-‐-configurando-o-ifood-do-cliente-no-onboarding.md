# Cadastro de loja na conta do iFood – Conceitos básicos

A empresa Realize TI, detentora do sistema KDoq Delivery é uma empresa homologada pelo  iFood.
O sistema iFood permite dois tipos de conta de aplicativo (centralizado e distribuído). O usuado pelo KDoQ é o aplicativo CENTRALIZADO.

- Antes de tudo precisamos do CNPJ ou merchantId do cliente (Fazer um link de com oobter)

## Como adicionar um novo estabelecimento no iFood

Uma vez logado (ti@kdoque.com.br) essa tela do painel do desenvoledor do ifood em https://developer.ifood.com.br/pt-BR/sign-in/ seguir os seguintes passos:

1. Acesse o menu Meus Apps e clique em KDoQ Delivery
![image](https://github.com/kdoq/documentacao/assets/1946293/dac49a8a-417f-48f1-9c20-f27b5e59a7da)

2. Na aba Permissões, clique em Pedir Autorização e localize a loja pelo merchantid ou pelo cnpj
![image](https://github.com/kdoq/documentacao/assets/1946293/426f11e4-b0e8-4a6d-806e-3ecd6b7d109b)


3. Confirme os dados da loja e envie a solicitação
![image](https://github.com/kdoq/documentacao/assets/1946293/5399544a-ee37-4103-9c90-79a08d1aa2a7)

4. O responsável pela loja receberá a solicitação e, assim que ela for aprovada através do Portal do Parceiro, você terá acesso aos dados dessa loja (de acordo com os módulos informados no cadastro do aplicativo) mas é preciso gerar um novo accessToken. O novo token der acesso é gerado automatcamente pelo processamento do KDoQ a cada 3 horas. Para que o token seja gerado automaticamente, a equipe de TI deverá ser acionada para forçar a atualização do token. 

## Como associar a loja do KDoQ ao iFood

Após associada a loja com sucesso no portal do desenvolvedor do iFood, é necessário associar o código do iFood ao estabelecimento no KDoQ.
Para isso você precisa se logar como o lojista e entrar na pagina https://app.kdoqdelivery.com.br/#!/dashboards/integracaoifood


No campo Merchant Id informe o número do cliente id (ex: 123a05f5-82da-449c-bc79-c7093975032e) e clique na opção Salvar.

Pronto, o lojista já está tem o seu KDOQ conectado com seu iFood. Com isso pode sincronizar seu cardapio e também chamar entregadores do ifood

