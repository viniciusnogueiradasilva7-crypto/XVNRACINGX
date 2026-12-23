# Desvie dos Blocos

Jogo de direção em 3D feito com HTML, CSS, JavaScript e [Three.js](https://threejs.org/). O jogador desvia do trânsito, coleta moedas e pode usar nitro.

## Como jogar

- **← / →**: virar para os lados
- **↑**: acelerar
- **↓**: frear
- **N**: ativar nitro (quando disponível)
- **Pausa**: pausar ou continuar
- No celular, use os controles na tela. A tela foi preparada para jogar com o aparelho na horizontal.
- Os efeitos de velocidade aumentam conforme você acelera; o som do motor começa após a primeira interação.

## Executar localmente

Abra `index.html` em um navegador moderno com WebGL habilitado. O Three.js r128 está incluído localmente em `three.min.js`, então não é necessária conexão com a internet para carregar a biblioteca.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub, por exemplo `desvie-dos-blocos`.
2. Envie os arquivos deste projeto para a raiz do repositório. O arquivo inicial deve se chamar `index.html`.
3. No repositório, abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
6. Aguarde a publicação. O GitHub mostrará o endereço do jogo na seção Pages.

## Tecnologias

- HTML5
- CSS
- JavaScript
- Three.js r128 (incluído localmente)

## Visual

A lataria metálica, as rodas detalhadas, os faróis e o emblema XVN dão identidade ao carro do jogador. As colisões consideram o ângulo do contato, variam o impulso, a rotação e os danos, e levantam partículas de intensidade proporcional à batida. A cidade, a vegetação e as marcações da pista usam instâncias para reduzir chamadas de desenho e manter a corrida mais fluida.

## Observações

O recorde, as moedas e alguns itens comprados ficam salvos no armazenamento local (`localStorage`) do navegador e, portanto, são específicos de cada navegador/dispositivo.
