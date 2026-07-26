# Laas Madames — Site de Link na Bio

Site estático (HTML, CSS e JavaScript puros) usado como link na bio do Instagram (@laasmadames).

## 📁 Estrutura do projeto

```
laas-madames-site-final/
├── index.html          → página principal do site
├── css/
│   └── style.css       → todos os estilos visuais e animações
├── js/
│   └── script.js       → efeito de clique (ripple) nos botões
├── imagens/
│   └── logo-loja.jpg   → logotipo em mármore usado no topo da página
├── dist/                → cópia pronta para publicação (idêntica à raiz)
└── README.md            → este arquivo
```

Não há nenhuma etapa de build, compilação ou instalação de dependências — o site funciona apenas abrindo o `index.html` em qualquer navegador.

## ▶️ Como visualizar o site no seu computador

1. Extraia o arquivo `.zip` em uma pasta.
2. Dê duplo clique no arquivo **`index.html`**.
3. O site abrirá no seu navegador padrão (Chrome, Safari, Edge, etc.).

Importante: mantenha sempre o `index.html` junto das pastas `css/`, `js/` e `imagens/` no mesmo diretório. Se algum desses arquivos for movido ou apagado, a imagem, o estilo ou as animações podem parar de funcionar.

## 🌐 Como publicar o site (deixar no ar com um link)

Você pode publicar gratuitamente usando qualquer um destes serviços:

### Opção 1 — Netlify (mais simples)
1. Acesse https://app.netlify.com/drop
2. Arraste a pasta inteira do site para a página.
3. Pronto — o Netlify gera um link público na hora.

### Opção 2 — Vercel
1. Acesse https://vercel.com
2. Crie um projeto novo e faça upload da pasta do site.

### Opção 3 — GitHub Pages
1. Crie um repositório no GitHub e envie todos os arquivos desta pasta.
2. Em "Settings → Pages", ative o GitHub Pages apontando para a branch principal.

### Domínio próprio
Se quiser usar um domínio próprio (ex: `linktr.laasmadames.com`), qualquer um dos serviços acima permite conectar um domínio personalizado nas configurações do projeto.

## ✏️ Como editar textos e links depois

- **Textos** (nome, frase, botões): abra o `index.html` em qualquer editor de texto e altere diretamente o conteúdo entre as tags.
- **Links dos botões**: procure por `href="..."` no `index.html` e substitua pela nova URL.
- **Cores, fontes e animações**: estão todas no arquivo `css/style.css`.
- **Logotipo**: substitua o arquivo `imagens/logo-loja.jpg` por uma nova imagem com o mesmo nome, ou atualize o caminho no `index.html` se o nome do arquivo for diferente.

## 🔗 Links atualmente configurados

| Botão / Ícone | Destino |
|---|---|
| Acessar loja online | https://laasmadames.com/ |
| Fazer pedido no WhatsApp | https://wa.me/5543991238896 (com mensagem automática) |
| Seguir no Instagram | https://www.instagram.com/laasmadames/ |
| Ícone Instagram (rodapé) | https://www.instagram.com/laasmadames/ |
| Ícone WhatsApp (rodapé) | https://wa.me/5543991238896 (com mensagem automática) |

## ⚠️ Texto de exemplo que pode ser revisado

A faixa de confiança abaixo dos botões contém frases genéricas de apoio à conversão:

- "Entrega para todo o Brasil"
- "Compra segura"
- "Atendimento personalizado"

Confirme se elas refletem a realidade atual da loja antes de divulgar o link amplamente. Se algo não se aplicar (por exemplo, se não há entrega para todo o Brasil), edite ou remova essa linha no `index.html` (procure pela classe `trust`).
