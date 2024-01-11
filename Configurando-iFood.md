# Cadastro de loja na conta do iFood – Conceitos básicos

A empresa Realize TI, detentora do sistema KDoq Delivery é uma empresa homologada pelo  iFood.
O sistema iFood permite dois tipos de conta de aplicativo (centralizado e distribuído). O usuado pelo KDoQ é o aplicativo CENTRALIZADO.


## Como adicionar um novo estabelecimento no iFood

Uma vez logado essa tela do painel do desenvoledor do ifood em https://developer.ifood.com.br/pt-BR/sign-in/ seguir os seguintes passos:

1. Acesse o menu Meus Apps no Portal do Desenvolvedor e selecione o aplicativo
2. Na aba Permissões, localize a loja pelo id ou pelo 
3. Confirme os dados da loja e envie a solicitação
4. O responsável pela loja receberá a solicitação e, assim que ela for aprovada através do Portal do Parceiro, você terá acesso aos dados dessa loja (de acordo com os módulos informados no cadastro do aplicativo) mas é preciso gerar um novo accessToken. O novo token der acesso é gerado automatcamente pelo processamento do KDoQ a cada 3 horas. Para que o token seja gerado automaticamente, a equipe de TI deverá ser acionada para forçar a atualização do token. 

## Como associar a loja do KDoQ ao iFood

Após associada a loja com suceso no portal do desenvolvedor do iFood, é necessário associar o código do iFood ao estabelecimento no KDoQ.

![image](https://github.com/kdoq/documentacao/assets/1946293/29084dc1-ec38-4602-9c47-703017284146)

No campo Merchant Id informe o número do cliente id (ex: 123a05f5-82da-449c-bc79-c7093975032e) e clique na opção Salvar.

Pronto, o lojista já está tem o seu KDOQ conectado com seu iFood. Com isso pode sincronizar seu cardapio e também chamar entregadores do ifood

