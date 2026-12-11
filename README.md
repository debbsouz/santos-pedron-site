# Site institucional — Santos Pedron Advogados

Site estático em HTML, CSS e JavaScript, com CSS próprio no próprio `index.html` e ícones Lucide via CDN. Não precisa de build.

Tipografia: Cormorant Garamond (títulos) e Manrope (textos e navegação). Paleta: preto profundo, grafite, marfim e dourado champanhe (variáveis em `:root`). A marca usa a logo oficial em `assets/`.

- `index.html`: site
- `assets/`: logo e foto oficiais (veja `assets/LEIA-ME.md`)
- `referencia/index-original.html`: código original do Dr. Alexsandro, preservado como referência
- `PENDENCIAS-CONFIRMACAO.md`: dados a confirmar antes da publicação

## Rodar localmente
Abra o `index.html` no navegador ou sirva a pasta com qualquer servidor estático, por exemplo:

    npx serve .

O formulário de contato **não armazena dados**: ele monta a mensagem no navegador e abre o WhatsApp.
