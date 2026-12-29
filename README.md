# Novo site do Centro Cultural Ensaio

Site estático do **Centro Cultural Ensaio (CCE)**, escola de teatro no bairro Garcia, em Salvador-BA.

Este repositório contém a nova versão do site, reorganizada a partir do conteúdo público de [centroculturalensaio.com](https://www.centroculturalensaio.com/). A identidade visual foi mantida: logo, preto, vermelho, laranja e branco.

**O site ainda não deve ser publicado.** A ida ao ar (GitHub Pages, domínio ou DNS) depende de autorização da direção.

## Como o site foi feito

- HTML, CSS e JavaScript puros
- Sem etapa de build
- Pode ser hospedado de graça em qualquer servidor de arquivos estáticos (incluindo GitHub Pages, quando autorizado)
- Conteúdo em português do Brasil

Essa escolha facilita a manutenção por uma escola pequena: para alterar um texto, basta editar o arquivo `.html` correspondente.

## Estrutura

```
index.html            Página inicial (hero, sobre, cursos, espetáculos, equipe, galeria, locação, contato)
cursos.html           Cursos, módulos, turmas, preços e links de pagamento
espetaculos.html      Espetáculos, elencos e agenda
professores.html      Professores e direção
locacao.html          Locação de salas e residência artística
inscricao.html        Como fazer a matrícula
privacidade.html      Política de privacidade
css/styles.css        Visual do site
js/main.js            Menu mobile e galeria
assets/img/           Logo e fotos otimizadas
assets/icons/         Ícones e favicon
sitemap.xml           Mapa do site
robots.txt            Instruções para buscadores
```

## Como ver o site no computador

Na pasta do projeto:

```bash
python3 -m http.server 8080
```

Depois abra [http://localhost:8080](http://localhost:8080).

Não é necessário instalar Node, banco de dados ou painel.

## Como editar o conteúdo

1. Abra o arquivo da página no editor de texto (por exemplo `cursos.html`).
2. Altere o texto entre as tags HTML.
3. Salve e atualize o navegador.

### Trocar uma foto

1. Coloque a nova imagem em `assets/img/`.
2. Prefira arquivos `.webp` ou `.jpg` leves (até cerca de 300 KB).
3. No HTML, troque o caminho em `src="assets/img/nome-do-arquivo.webp"`.
4. Atualize também o texto `alt`, que descreve a foto para acessibilidade e busca.

### Trocar telefone, WhatsApp ou e-mail

Procure nos arquivos HTML por:

- `(71) 99716-7872`
- `https://wa.me/5571997167872`
- `centroculturalensaio@gmail.com`

Atualize todas as ocorrências, inclusive o botão flutuante de WhatsApp.

### Pontos marcados como TODO

Caixas tracejadas em laranja indicam informação que **não estava clara ou não foi encontrada** no site atual. Não inventamos preço, data, depoimento ou horário. Quando a escola confirmar o dado, substitua o texto do TODO pelo conteúdo oficial e remova a caixa.

## Como publicar (somente com autorização)

Quando a direção autorizar a publicação:

1. Envie este repositório para o GitHub.
2. Em **Settings → Pages**, escolha a branch principal e a pasta raiz (`/`).
3. Só então aponte o domínio `centroculturalensaio.com` para o GitHub Pages, se essa for a decisão.

Não altere DNS nem ative GitHub Pages antes dessa autorização.

Enquanto o site novo não for ao ar, mantenha o endereço canônico e o `sitemap.xml` apontando para o domínio oficial apenas como preparação. Depois da publicação, confira se as URLs do sitemap batem com os arquivos publicados.

## SEO já incluído

- Título e descrição em cada página
- Open Graph e imagem de compartilhamento
- Favicon
- `sitemap.xml` e `robots.txt`
- HTML semântico (`header`, `nav`, `main`, `section`, `footer`)
- Textos alternativos nas imagens

## Contato institucional usado no site

- Endereço: Avenida Leovigildo Filgueiras, 58 — Garcia — Salvador/BA
- WhatsApp: (71) 99716-7872
- Telefones: (71) 3018-7122 e (71) 3328-3628
- E-mail: centroculturalensaio@gmail.com
- Instagram: [@centroculturalensaio](https://www.instagram.com/centroculturalensaio)
- Facebook: [CENTROCULTURALENSAIO](https://www.facebook.com/CENTROCULTURALENSAIO/)
- YouTube: [@centroculturalensaio_cce](https://www.youtube.com/@centroculturalensaio_cce)
