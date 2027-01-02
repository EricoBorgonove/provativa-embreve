# Provativa: site principal

Página de apresentação de provativa.com.br, com os botões que levam ao cadastro e à entrada em
app.provativa.com.br. O sistema fica em outro repositório, `provativa`.

Quando uma etapa entrar no ar, atualize em `index.html` a lista "Da turma ao resultado" (use
`class="estado ativo"` e "Disponível", ou `class="estado teste"` e "Em teste") e as respostas em "Dúvidas". Os arquivos de `assets/` ficam
30 dias em cache: ao trocar um deles, mude também o nome.

`privacidade.html` e `termos.html` abrem em `/privacidade` e `/termos`, os endereços que o sistema usa
no cadastro. Ao mudar um texto de forma importante, troque a data e a versão no começo da página.

Site estático (HTML, imagens e fontes, sem JavaScript) servido por nginx em um contêiner Docker.

## Subir pelo Dokploy

1. Coloque esta pasta em um repositório Git (por exemplo, `provativa-embreve`).
2. No Dokploy, crie uma **Application** apontando para o repositório.
3. Em **Build Type**, escolha **Dockerfile** (arquivo `Dockerfile`, na raiz).
4. Em **Domains**, adicione `provativa.com.br` e `www.provativa.com.br`, com **porta 80** e **HTTPS (Let's Encrypt)** ligado.
5. Clique em **Deploy**.

## DNS (onde ficam os nameservers do domínio)

Edite a zona DNS no painel onde os nameservers do domínio apontam (se forem os da HostGator, use o editor de zona DNS de lá):

| Tipo | Nome | Valor |
| --- | --- | --- |
| A | `@` | IP da VPS |
| A (ou CNAME) | `www` | IP da VPS (ou `provativa.com.br`) |

- **Não mude os nameservers** e **não apague registros MX e TXT**: eles mantêm o e-mail `contato@provativa.com.br` funcionando.
- Remova apenas registros A antigos de `@` e `www` que apontem para a hospedagem anterior.
- Confira a propagação: `dig +short provativa.com.br` deve mostrar o IP da VPS.
- O certificado HTTPS só é emitido depois que o DNS apontar para a VPS.

## Testar localmente

```
docker build -t provativa-embreve .
docker run --rm -p 8080:80 provativa-embreve
```

Abra http://localhost:8080.
