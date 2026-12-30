# Overlay Expedition (Path of Exile 2)

Overlay para Windows que ajuda na Expedition, marca no mapa o que ainda falta fazer e destaca no Atlas o que vale a pena. Ele desenha por cima do jogo, em português.

## [⬇️ Baixar a versão mais nova (.zip)](https://github.com/Dellinghausen/OverlayExpedition-Release/releases/latest/download/OverlayExpedition.zip)

Baixe só o `.zip`. Os outros arquivos da release (`.exe` e `manifest.json`) são usados pelo botão de atualizar, e os "Source code" do GitHub não são o programa.

> [!WARNING]
> O overlay **lê a memória do jogo**. Ele só lê: não escreve, não clica e não aperta teclas por você.
> Mesmo assim, ferramentas desse tipo vão contra as regras da GGG e **podem causar ban da conta**. Use só se aceitar esse risco.

## O que ele faz

| Função | O que mostra |
|---|---|
| Grand Expedition | Planeja a rota das bombas buscando o máximo de runas diferentes até o maior Remnant, mostra onde colocar cada uma e quando vale rolar um Remnant |
| Expedition em mapa | Qual prêmio pegar em cada Remnant, ou se vale rolar |
| Beacon do Templo | Onde está o Templo de Atziri, até você concluir |
| Mecânica da liga | Onde estão os mantimentos que faltam |
| Ritual | Os altares que faltam e o tributo que sobrou; os já feitos ficam com uma marca discreta enquanto houver tributo |
| Alerta de tributo | Aviso na tela se você sair do mapa sem gastar o tributo |
| Defer do Ritual | Selo nas ofertas que valem 1 divine ou mais (ajustável): adiar de novo, guardada ou nova, com legenda ao lado da janela |
| Abyss, Breach e Summoning Circle | Onde estão, no mapa aberto. No Summoning Circle, também a runa de uso extra, quando você chega perto |
| Boss do mapa | A arena ou o boss, enquanto ele estiver vivo. Em alguns mapas, a marca fica um pouco ao lado do local da luta ou só aparece de perto |
| Espelhos do Delirium | O espelho que você passou perto e não pegou, no mapa aberto |
| Cristais do Templo | Quantos cristais você tem |
| Alvos no Atlas | Hideouts com recompensa, bosses, mapas especiais, únicos e mantimentos, com uma lista do que já dá para rodar |
| Tropas no Atlas | Postos com Seraph of Blind Devotion ou Execratus Poleaxe |
| Barcos no Atlas | O que tem na ilha de cada rumor, embaixo de cada barco |
| Mini mapa do Atlas | Os mapas que você já viu e onde está olhando. Só mostra o mapa; dá para arrastar pelo título e mudar de lugar |
| Ganho por hora | Quantos divines você está pegando por hora |
| Valor do baú | Com uma aba de moedas ou runas aberta: os 5 montes que mais valem e o total da aba |
| Aviso de versão nova | Avisa no hideout quando sair atualização |

Cada função pode ser ligada ou desligada no menu, separado em quatro abas:

<img src="menu.png" alt="As quatro abas do menu de opções do overlay" width="840">

## Precisa de

- Windows 10 ou 11 de 64 bits.
- Path of Exile 2 **com o jogo em inglês**, na versão **1.0.x**. Do 1.1 em diante ele não abre: espere uma versão nova.
- Testado só na versão da Steam, em tela ultrawide 3440x1440. Outras resoluções foram pouco testadas.

## Instalar

1. Baixe o `.zip` pelo link acima.
2. Extraia **tudo** para uma pasta sua, como a Área de Trabalho. Não rode de dentro do `.zip` nem coloque em "Arquivos de Programas".
3. Abra o jogo e entre com o personagem em uma zona.
4. Abra `OverlayExpedition.exe`. Na primeira vez demora alguns segundos.

O programa não tem assinatura digital, então o Windows (SmartScreen) ou o antivírus podem alertar ou bloquear. No SmartScreen, o caminho é **Mais informações > Executar assim mesmo**. Se não confiar em quem enviou, não abra.

## Usar

| Tecla | Ação |
|---|---|
| `F6` | Recalcula a rota |
| `F7` | Esconde em etapas: painel, depois marcadores, depois tudo; o 4º toque volta. No menu dá para deixar só esconde/mostra |
| `F8` | Abre o menu de opções |

- **Para sair:** clique no ícone perto do relógio e em **Sair do Overlay Expedition**. Ele também fecha junto com o jogo.
- **A rota não muda sozinha:** se algo mudar, o overlay avisa o motivo e espera você apertar `F6`.
- **Menus do jogo:** o overlay sai da frente do inventário e da janela do Ritual. No Atlas, ele mostra os alvos, os barcos e o mini mapa. Dentro do Templo e com o **Temple Console** aberto, o painel lateral some e fica só a faixa no alto.
- **Painel à esquerda:** desligue **Painel nas quests** no menu. Ele fica no canto de baixo, sem fundo, sem cobrir a vida.
- **Fundo do painel:** em **Geral > Escuridão do fundo** você deixa o fundo mais claro ou mais escuro.
- **Mini mapa:** o jogo carrega o Atlas aos pedaços, então ele vai se completando conforme você arrasta e fica salvo. Para mudar o mini mapa de lugar, arraste pelo título; o botão **Padrão** no menu volta ao lugar original.
- **Ganho por hora:** é o valor bruto (não desconta gastos) e não conta itens raros, mágicos, waystones nem tablets. O botão **Zerar** fica no menu.
- **Valores:** no menu você define a partir de quantos divines um prêmio passa na frente das runas (padrão 1) e abaixo de quanto vale rolar (padrão 0,5).

## Atualizar

Quando sair uma versão nova, aparece **Versão nova do overlay** no alto da tela, no hideout. Nada muda sozinho:

1. Aperte `F8`.
2. Clique em **Atualizar agora**.

Ele baixa daqui do GitHub, confere o arquivo, troca e reabre. Suas opções continuam. Para não receber o aviso, desligue **Aviso de versão nova** no menu.

## Internet e arquivos

- Os preços vêm do [poe.ninja](https://poe.ninja), ao abrir e a cada 30 minutos.
- Com o aviso de versão ligado, ele consulta este repositório nos mesmos horários.
- Nenhum dado seu é enviado.
- A pasta `dados`, ao lado do programa, guarda suas opções, o mini mapa, o ganho por hora e o registro (`overlay.log`).

## Deu problema?

| O que aconteceu | O que fazer |
|---|---|
| "O Path of Exile 2 não está aberto" | Abra o jogo antes do overlay |
| "Não achei o estado do jogo" | Entre numa zona com o personagem e abra de novo |
| "O overlay já está ligado" | Feche pelo ícone perto do relógio |
| Outro erro | Envie o arquivo `dados\overlay.log` para quem te passou o overlay |

## Créditos

- Leitura do jogo: POE2Radar (MIT).
- Visual do menu inspirado no [Guia do Exilado](https://github.com/zahduk/guia-do-exilado) (MIT).
- Fontes: Cinzel (OFL) e Fontin, de exljbris.
- Licenças na pasta `licencas` do `.zip`.

Projeto de fã, sem vínculo com a Grinding Gear Games.
