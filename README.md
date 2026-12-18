# PullPlan

Planeje quantos pulls guardar para cada personagem ou arma em **Honkai: Star Rail**, **Arknights: Endfield** e **Silver Palace**. O painel mostra quanto falta hoje e se a sua renda cobre a meta até o fim do banner.

**[Abrir o PullPlan no navegador]([https://eventhorizonark-stack.github.io/pullplan-app/](https://eventhorizonark-stack.github.io/pullplan-app/downloads/PullPlan.html?utm_source#home))** — grátis, sem instalar e sem login. Funciona no celular e no computador; o perfil fica salvo no navegador em que você usa.

Também dá para baixar: **[Windows x64](https://github.com/eventhorizonark-stack/pullplan-app/releases/latest/download/PullPlan-Windows.exe)** · [ZIP portátil](https://github.com/eventhorizonark-stack/pullplan-app/releases/latest/download/PullPlan-PC.zip) · [Novidades](NOVIDADES.md) · [Ver versões](https://github.com/eventhorizonark-stack/pullplan-app/releases) · [Enviar sugestão ou crítica](https://github.com/eventhorizonark-stack/pullplan-app/issues/new/choose)

> [!IMPORTANT]
> Desenvolvi o PullPlan com ajuda de inteligência artificial. Ainda pode haver erros nos cálculos, nas regras dos jogos e na interface. Confira o banner no jogo antes de gastar seus recursos. Se algo parecer errado, [conte o que aconteceu](https://github.com/eventhorizonark-stack/pullplan-app/issues/new?template=erro.yml).

## Como começar

| Se você quer… | Escolha |
| --- | --- |
| Usar no navegador, sem instalar nada | **[Abrir o PullPlan](https://eventhorizonark-stack.github.io/pullplan-app/)** no celular ou no computador. O perfil fica salvo no navegador usado; em outro aparelho, importe o seu backup JSON. |
| Levar o planejamento do HTML baixado para o site | Exporte o backup JSON no arquivo antigo e importe no site em **Configurações → Importar backup JSON**. O site não importa o arquivo antigo sozinho. |
| Abrir no Windows e consultar novas versões | **PullPlan-Windows.exe** para Windows x64. Na primeira vez, escolha **Não** se ainda não tem o app. |
| Usar sem instalar nada no computador | Extraia **PullPlan-PC.zip** e abra **PullPlan.html** com dois cliques. |
| Atualizar um perfil que já usa | Exporte o backup, feche as abas do app, abra o executável e escolha **Sim**. Selecione o **PullPlan.html** original e confirme. |

> [!WARNING]
> **Antes de atualizar um arquivo baixado, faça um novo backup do seu planejamento.** Vale para o HTML, o ZIP e o atualizador do Windows. No site, faça um backup de vez em quando: o perfil fica só no navegador do aparelho.
>
> Abra **Configurações e backup → Exportar backup JSON**. Confira se o arquivo `.json` foi baixado e guarde-o em uma pasta separada. Só então feche as abas do PullPlan e atualize.
>
> O HTML portátil precisa ser atualizado manualmente. Substitua o `PullPlan.html` na mesma pasta, mantenha o nome do arquivo e reabra no mesmo navegador e perfil.

O site e os downloads são gratuitos e dispensam login. O executável ainda não tem assinatura digital. Se o Windows bloquear, mantenha as proteções ativas e use o ZIP portátil. Se usou **Code → Download ZIP**, extraia o arquivo e abra a pasta [downloads](downloads). Você pode abrir o **PullPlan.html** com dois cliques. Para enviar o app a outra pessoa, compartilhe só o link do site ou o **PullPlan-PC.zip**.

1. Entre na **Biblioteca**, abra o jogo, confira as regras e preencha o saldo.
2. Escolha **Nova meta**. Informe o personagem, as datas, os contadores e as cópias que deseja. A assinatura é opcional.
3. No **Painel**, compare a reserva atual com a previsão para o fim do banner. Em **Personalizar painel**, escolha jogos ou personagens e ordene os cartões.

![Painel do PullPlan com os saldos de três jogos e uma rota de banners](imagens/painel.png)

*Simulação com saldos e datas fictícios. Um perfil novo começa com os três jogos, sem metas, personagens, imagens ou saldo.*

## Como ler uma previsão

No exemplo acima, a Feixiao tem **48 pulls feitos**. Os 15.970 jades cobrem 99 pulls e os 9 passes elevam a reserva para 108. Com teto de 180, faltam 24 pulls hoje. Como ainda sobram 130 jades, é preciso juntar mais **3.710 jades**. A previsão considera também a renda futura até o encerramento.

A barra separa os pulls feitos, a parte coberta pelo saldo e o que falta. As moedas de cada jogo ficam separadas. Se duas metas usam o mesmo saldo, o plano reserva os recursos na ordem dos gastos. Mudar a posição dos cartões mantém essa ordem.

[Veja 12 reservas no mapa](GUIA.md#como-ler-a-rota) · [Entenda os contadores de cada jogo](GUIA.md#como-funcionam-os-contadores) · [Atualização e backup](GUIA.md#como-atualizar) · [Privacidade](PRIVACIDADE.md)

## O que você mudaria?

- Em qual tela você demorou mais para descobrir o que fazer?
- Que informação gostaria de ver logo ao abrir o painel?
- A previsão bateu com a sua conta no jogo? Se divergiu, em qual etapa?
- O que atrapalhou o uso no celular ou no computador?

Escolha **Sugestões e críticas** no fim do Painel ou nas Configurações. Você também pode usar os formulários abaixo.

[Propor uma melhoria](https://github.com/eventhorizonark-stack/pullplan-app/issues/new?template=sugestao.yml) · [Fazer uma crítica](https://github.com/eventhorizonark-stack/pullplan-app/issues/new?template=critica.yml) · [Relatar um erro](https://github.com/eventhorizonark-stack/pullplan-app/issues/new?template=erro.yml) · [Acompanhar respostas](https://github.com/eventhorizonark-stack/pullplan-app/issues)

Para publicar é preciso uma conta do GitHub. O texto e o nome da conta ficam públicos. Use dados fictícios e guarde seu backup para você. [Veja como enviar um relato útil](CONTRIBUTING.md).

## Sobre o projeto

Projeto independente em português brasileiro, sem vínculo oficial com os jogos ou seus estúdios. Este repositório reúne a distribuição do aplicativo, seus guias e as contribuições da comunidade.

[Licença MIT](LICENSE) · [Licença do Go](GO-LICENSE.txt) · Os avisos das demais dependências acompanham o HTML.
