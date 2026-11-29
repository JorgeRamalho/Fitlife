# FitLife

Site de uma academia para quem quer conhecer as modalidades, comparar os planos e se matricular, com uma loja de suplementos na mesma página.

🌐 **Site:** [https://fitlife-mocha.vercel.app/](https://fitlife-mocha.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/Fitlife](https://github.com/JorgeRamalho/Fitlife)

## Sobre

O FitLife é a página de apresentação de uma academia. Em um único site estático, mostra a estrutura da unidade, as modalidades, os planos, a equipe, os depoimentos e um formulário de matrícula. A loja de suplementos e acessórios fica na mesma página, com o carrinho guardado no navegador e sem servidor por trás.

## Funcionalidades

- Navegação por seções (sobre, modalidades, planos, loja, treinadores, depoimentos, cadastro e contato), com menu recolhível em telas menores, seção ativa conforme a rolagem e botão para voltar ao topo.
- Carrossel da estrutura e dos treinos, com setas, indicadores, avanço automático a cada 5 segundos e barra de progresso. O avanço automático fica desligado quando o sistema pede menos movimento.
- Modalidades na página: musculação, CrossFit, spinning, yoga e pilates, boxe e muay thai, e dança fitness.
- Planos Essencial (R$ 89/mês), Premium (R$ 149/mês) e Elite (R$ 249/mês), cada um com a lista do que inclui.
- Loja com 12 produtos (proteínas, performance, vitaminas, snacks e acessórios), busca, filtro por categoria, quantidade e carrinho gravado no navegador. A finalização esvazia o carrinho e avisa que a retirada é na recepção; não há pagamento online.
- Formulário de matrícula em três etapas (dados pessoais, objetivo e plano), com máscara de telefone, CPF e CEP, validação de idade entre 14 e 100 anos e cálculo de IMC quando peso e altura são preenchidos. A confirmação aparece na própria página; os dados não são enviados a um servidor.
- Destaque inicial com contadores animados, equipe de treinadores, depoimentos e mapa de contato.

## Tecnologias

- HTML, CSS e JavaScript, sem framework e sem `package.json`
- CSS separado em variáveis, reset, layout, componentes, responsivo, marca, loja e carrossel
- JavaScript em `js/main.js`, `js/carousel.js`, `js/form.js` e `js/shop.js`
- Google Fonts (Bebas Neue, Inter e Oswald)
- Marca em SVG e fotos remotas do Unsplash
- `localStorage` para guardar o carrinho

## Como executar

Não há dependências para instalar. Clone o repositório e abra o site no navegador:

```bash
git clone https://github.com/JorgeRamalho/Fitlife.git
cd Fitlife
```

Abra o arquivo `index.html` direto no navegador ou sirva a pasta com um servidor local:

```bash
python3 -m http.server 8080
```

O site abre em `http://localhost:8080`.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página única do site |
| `css/` | Estilos de layout, componentes, loja, carrossel e telas menores |
| `js/` | Navegação, carrossel, formulário e loja |
| `assets/brand/` | Logo, selo e favicon em SVG |
| `site.webmanifest` | Dados para atalho na tela inicial |
| `CHANGELOG.md` | Registro das alterações do projeto |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
