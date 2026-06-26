# ShopEasy Marketplace

Site estático pronto para GitHub + Vercel.

## Como publicar na Vercel
1. Envie estes arquivos para um repositório no GitHub.
2. Entre na Vercel.
3. Clique em Add New Project.
4. Escolha o repositório.
5. Framework: Other / Static.
6. Deploy.

## Admin
O e-mail de admin visual já está definido como:
`briangabrielfsoares@gmail.com`

Por segurança, a senha real NÃO fica salva no código frontend. Para login real, use Firebase Authentication.

## Pagamento real
O checkout tem Pix e Mercado Pago em modo visual/demo. Para aceitar dinheiro real, crie uma API segura com Mercado Pago usando variáveis de ambiente:

- MERCADO_PAGO_ACCESS_TOKEN
- MERCADO_PAGO_PUBLIC_KEY

Nunca coloque Access Token diretamente em HTML/JS público.
