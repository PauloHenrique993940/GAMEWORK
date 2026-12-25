# Dave & the Papaya Temple

> Um jogo de plataforma em pixel art ambientado em um templo escondido na selva.

## Sobre o jogo

Dave explora um templo antigo, atravessa plataformas e perigos, coleta gemas e procura a chave que abre a saída. O jogo roda direto no navegador e foi feito em JavaScript e Canvas, sem bibliotecas, instalação ou servidor.

## Como jogar

1. Abra [`GAME/dave-jungle-temple.html`](GAME/dave-jungle-temple.html) em um navegador moderno.
2. Pressione uma tecla de movimento ou clique/toque na área do jogo para começar.
3. Atravesse o templo, pegue as gemas e a chave e alcance a porta.

Também é possível hospedar o arquivo em qualquer servidor estático. Não há etapa de compilação.

## Controles

| Ação | Teclado | Toque |
| --- | --- | --- |
| Mover | `←` / `→` ou `A` / `D` | Botões direcionais na tela |
| Pular | `Espaço`, `↑` ou `W` | Botão de pulo na tela |
| Reiniciar após vitória ou derrota | `Enter` ou `R` | Botão exibido na tela |
| Som | `M` | Controle de áudio na tela |

## Objetivo e mecânicas

- Explore o percurso e recolha as gemas indicadas no HUD.
- Encontre a chave para liberar a porta do templo.
- Evite espinhos, água e inimigos. O HUD mostra as vidas restantes.
- Use os pontos de controle do percurso para retomar a exploração mais adiante após uma queda.
- O jogo começa em uma tela de demonstração; qualquer entrada inicia a partida.

## Arquivos

```text
.
├── README.md
└── GAME/
    └── dave-jungle-temple.html
```

O HTML inclui marcação, estilos, sprites em pixel art, cenário, lógica de jogo, controles, HUD e áudio. Os gráficos são desenhados e armazenados em canvases gerados pelo próprio código; não há imagens externas ou dependências para instalar.

## Compatibilidade

Use uma versão atual do Chrome, Firefox, Edge ou Safari com suporte a Canvas 2D, `requestAnimationFrame` e Web Audio. Em dispositivos móveis, abra o arquivo por um servidor web para evitar restrições do navegador a arquivos locais e use os controles na tela.

## Solução de problemas

- **A página abriu, mas o jogo não responde:** clique ou toque na área do jogo para assumir o controle.
- **Sem áudio:** confira o botão de som e o volume do dispositivo. Navegadores podem aguardar a primeira interação antes de liberar áudio.
- **Tela em branco ao abrir como arquivo local:** sirva a pasta com qualquer servidor estático e abra o endereço local gerado por ele.

## Desenvolvimento

O projeto é intencionalmente autocontido. Para editar o jogo, altere `GAME/dave-jungle-temple.html` e recarregue a página. Não é necessário instalar pacotes nem executar uma etapa de build.

## Licença

Nenhuma licença foi especificada neste repositório. Consulte o proprietário antes de redistribuir ou reutilizar o código e os elementos do jogo.
