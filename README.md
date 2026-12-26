# Top Gear 3D (navegador)

Jogo de corrida 3D no navegador, feito como homenagem ao clássico de
SNES: campeonato com classificação, níveis de dificuldade, nitro,
danos, pit stop para gasolina e pneus, e curvas que jogam o carro
para fora da pista se entrar rápido demais.

**Esta é a versão de navegador, escrita do zero.** Não é a versão de
SNES, não contém ROM nenhuma e não usa nenhum arquivo do jogo
original.

## Como rodar

Abra o arquivo `index.html` no navegador, ou sirva a pasta com
qualquer servidor estático:

```bash
python3 -m http.server
```

Depois abra `http://localhost:8000`. Não precisa instalar nada.

## Estado do projeto

Jogável e em evolução. Sugestões e relatos de problema são bem-vindos
pelas *issues* do GitHub.

## Aviso

Projeto de fã, sem afiliação com os donos da marca Top Gear nem com
qualquer fabricante de console. Os nomes citados pertencem aos seus
respectivos donos.

## Licença

O código do jogo é MIT — veja o arquivo [LICENSE](LICENSE).

A biblioteca 3D em `assets/three.min.js` é o
[Three.js](https://threejs.org), © 2010-2026 Three.js Authors,
licença MIT (SPDX-License-Identifier: MIT) — o aviso de licença está
preservado no fim do próprio arquivo.
