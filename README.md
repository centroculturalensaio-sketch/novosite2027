# Site do Centro Cultural Ensaio

Site estático do **Centro Cultural Ensaio (CCE)**, escola de teatro e espaço cultural no Garcia, em Salvador-BA.

O conteúdo está em português. A página é um único arquivo HTML, com CSS e JavaScript no próprio `index.html`. Não há etapa de build, Node, banco de dados nem painel.

## Estrutura

```
index.html                 Página única do site (textos, links, estilos e scripts)
assets/                    Fotos, logos, favicon e fontes
assets/fonts/              Fontes usadas no visual (Fraunces, Inter, JetBrains Mono)
assets/nomes/              Retratos da seção Grandes nomes
.nojekyll                  Impede o GitHub Pages de processar o site com Jekyll
.github/workflows/pages.yml  Publicação automática no GitHub Pages
README.md                  Este arquivo
```

Os caminhos no HTML são relativos (`assets/...`). Mantenha `index.html` na raiz do repositório e a pasta `assets/` ao lado dele.

## Como editar o conteúdo

Abra `index.html` em um editor de texto. Altere o trecho desejado, salve e atualize o navegador.

### Textos

Os textos visíveis estão no HTML, entre as tags. Procure a seção pelo título (Sobre, Cursos, Espetáculos, Matrícula, Contato etc.) e substitua o texto, sem apagar as tags ao redor.

### Links de PagSeguro e Sympla

Os botões de matrícula apontam para links curtos do PagSeguro (`https://pag.ae/...`). Procure em `index.html` por:

- `pag.ae` — links de pagamento da matrícula (promoção, Curso de Teatro, Infantil, EAD, planos e Curso Livre) e da camisa oficial do CCE
- `data-pg` — nome do plano que aparece no lembrete depois do clique; atualize junto com o link
- `data-compra` — item da loja (hoje, a camisa oficial); o lembrete pede nome, tamanho, telefone e comprovante por e-mail
- `sympla.com.br` e `bileto.sympla.com.br` — ingressos e página do produtor no Sympla

Troque só a URL (e o `data-pg`, se o nome do plano mudar). Não remova `target="_blank"` nem `rel="noopener"`.

WhatsApp, e-mail, telefones e redes sociais também estão no mesmo arquivo (`wa.me`, `mailto:`, `tel:`, Instagram, Facebook, YouTube).

### Fotos

1. Coloque a nova imagem em `assets/` (ou em `assets/nomes/` para os retratos da seção Grandes nomes).
2. Prefira o mesmo nome de arquivo da foto antiga, para não precisar mexer no HTML.
3. Se o nome mudar, atualize o caminho em `src="assets/..."`.
4. Atualize o texto `alt` da imagem, que descreve a foto para acessibilidade.

Logos: `assets/logo-cce.png` (topo) e `assets/logo-cce-claro.png`. Favicon: `assets/favicon.png`.

Não apague `assets/fonts/`: o visual do site depende dessas fontes.

## Como ver o site no computador

Na pasta do repositório:

```bash
python3 -m http.server 8080
```

Depois abra [http://localhost:8080](http://localhost:8080).

Abrir o `index.html` direto pelo disco (`file://`) pode falhar em fontes e scripts. Use o servidor local.

## Como o deploy funciona

O workflow `.github/workflows/pages.yml` publica a raiz do repositório no GitHub Pages sempre que há um push na branch padrão (`main`).

O endereço provisório fica no formato:

`https://centroculturalensaio-sketch.github.io/novosite2027/`

Não há domínio próprio nem DNS configurados neste repositório.

### Ativar o GitHub Pages (se ainda não estiver ativo)

1. No GitHub, abra o repositório e vá em **Settings → Pages**.
2. Em **Build and deployment**, em **Source**, escolha **GitHub Actions**.
3. Se o Pages não tiver sido ligado automaticamente, faça esse passo uma vez. Depois disso, cada push em `main` republica o site.

Enquanto o pull request não for mesclado em `main`, o workflow ainda não publica. Depois do merge, acompanhe a execução em **Actions**.
