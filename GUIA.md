# Guia do PullPlan

[Voltar aos downloads](README.md) · [Abrir o PullPlan no navegador](https://eventhorizonark-stack.github.io/pullplan-app/downloads/PullPlan.html#dashboard) · [Fazer uma pergunta ou sugestão](https://github.com/eventhorizonark-stack/pullplan-app/issues/new/choose)

## Como funcionam os contadores

Os números abaixo descrevem os modelos de planejamento do aplicativo. Preços e garantias podem mudar entre versões ou tipos de banner. Confira **Biblioteca → jogo → Regras** antes de usar. Silver Palace e Endfield pedem confirmação das regras antes de mostrar a previsão.

| Jogo | Custo de referência | Personagem limitado | Assinatura |
| --- | --- | --- | --- |
| Honkai: Star Rail | 160 jades | Até 90 para um cinco estrelas. Sem garantia do destaque, o pior caso é perder o 50/50 aos 90 e gastar outros 90. | Cone com contador próprio e até 80 por cinco estrelas. O saldo é compartilhado. |
| Arknights: Endfield | 500 Oroberyl | O contador de 80 mede a raridade. A proteção de 120 para o destaque vale uma vez por edição. O modelo considera os marcos de 240 para cópias. | O Arsenal usa pacotes de 10 armas por 1.980 tickets. Os tickets previstos são estimativas. |
| Silver Palace | 160 Reactor Crystals | O contador de 100 do destaque continua após perder o 50/50. | O Motive usa contador próprio de até 80. Os bilhetes são separados. |

Sem nenhuma cópia, E1 em HSR exige a personagem base e uma cópia. Sem pity ou garantia, reserve até 360 pulls, equivalentes a 57.600 jades sem passes. Se já tiver E0, selecione esse nível em **Atual**.

Com 80 de pity e o próximo destaque garantido em HSR, uma cópia custa até 10 pulls ou 1.600 jades. É o custo antes de usar o saldo. Se já tiver dois passes e 319 jades, ainda faltam 961 jades.

## Cenários de 50/50 no painel

Em **Personalizar painel**, escolha a visualização por personagem. Nas metas de Honkai: Star Rail com cenários de 50/50, use as setas para comparar quantos pulls faltam se você ganhar todas as disputas ou perder uma ou mais vezes. Em **Ver todos os cenários**, compare os resultados lado a lado.

Cada triângulo marca o custo de um cenário na escala da barra. Com duas cópias e sem garantia, ganhar os dois 50/50 custa até 180 de 360 pulls. Se também quiser garantir um cone de até 160 pulls, o mesmo cenário ocupa 340 de 520 pulls. Por isso o primeiro triângulo muda de lugar. A porcentagem de chance acumulada é a probabilidade de perder até aquele número de disputas.

## Como ler a rota

Se quatro ou mais reservas começarem no mesmo dia, toque no número no mapa ou em **Ver metas**. Escolha o personagem para destacar a linha e comparar a estreia com o fim do banner. Em **Ampliar → Lista**, todos os jogos aparecem por data de encerramento.

Veja a simulação com 12 metas nos três jogos. Os personagens e as datas servem de exemplo.

[Ver o mapa no computador](imagens/reservas.png) · [Ver a escolha da meta no celular](imagens/reservas-celular.png)

## O que entra na conta

- **Saldo de hoje** inclui o que você já juntou. Os passes utilizáveis são descontados antes da moeda. Uma fração de pull continua valendo para o déficit em moeda.
- **Renda por dia** deve representar o que você espera receber regularmente. Registre eventos e recompensas pontuais como entradas futuras para evitar contá-los duas vezes.
- **Garantia prevista** depende da renda e das regras informadas. Toque no retrato para comparar a estreia com o fim do banner.
- **Depende do banner anterior** significa que a meta caberia sozinha, mas pode faltar saldo depois de reservar as anteriores. Teste pular uma delas antes de mudar o plano.
- **Concluir** registra quanto você gastou. Informe apenas gastos ainda não descontados. Se a assinatura continua pendente, conclua apenas o personagem.

## Como atualizar

### Usar pelo site

O site é atualizado junto com cada versão nova: recarregue a página para abrir a versão mais recente. O perfil continua no mesmo navegador e não é sincronizado entre aparelhos.

Faça backups de vez em quando: abra **Configurações e backup → Exportar backup JSON**, confira se o arquivo `.json` foi baixado e guarde-o em uma pasta separada. O perfil fica só no navegador e no aparelho em que você usa, inclusive no site.

### Migrar do HTML baixado para o site

1. No arquivo antigo (HTML, ZIP ou atualizador do Windows), abra **Configurações e backup → Exportar backup JSON** e guarde o arquivo.
2. Abra o site no mesmo navegador e entre em **Configurações → Importar backup JSON**.
3. Escolha o arquivo exportado e confira a prévia antes de substituir o perfil.
4. Verifique metas, saldos e imagens antes de abandonar a cópia antiga.

O site não importa o planejamento do arquivo baixado sozinho: o perfil fica preso ao endereço em que foi criado.

### Atualizar a versão baixada

> [!WARNING]
> **Antes de cada atualização, faça um novo backup do seu planejamento.** Isso vale para o HTML, o ZIP e o atualizador do Windows.
>
> Na versão que você usa hoje, abra **Configurações e backup → Exportar backup JSON**. Confira se o arquivo `.json` foi baixado e guarde-o em uma pasta separada. Só então feche as abas do PullPlan e atualize.
>
> O HTML portátil precisa ser atualizado manualmente. Substitua o `PullPlan.html` na mesma pasta, mantenha o nome do arquivo e reabra no mesmo navegador e perfil.

- **Windows x64** — Abra `PullPlan-Windows.exe`. Na primeira abertura, escolha **Sim** e selecione o `PullPlan.html` que já usa. Nas próximas vezes, consulte o GitHub pelo executável e confirme a versão antes da troca.
- **HTML ou ZIP** — Baixe o novo HTML ou extraia-o do ZIP. Ao substituir o arquivo antigo, evite deixar o novo com um nome como `PullPlan (1).html`.

Ao reabrir, confira seu saldo e suas metas. A cópia com extensão `.anterior` guarda somente o programa. É o JSON que permite recuperar o planejamento.

O atualizador reconhece os pacotes originais da série 0.3. Um HTML modificado pode exigir atualização manual. O executável atualiza o HTML. Se uma versão futura mudar o próprio executável, baixe o novo arquivo pelos downloads oficiais deste projeto.

## Se o saldo não aparecer

Primeiro, confira o endereço do HTML, o navegador e o perfil usados antes. Evite janelas anônimas. Se ainda tiver acesso à versão antiga, exporte o JSON ali. No destino, abra **Configurações → Importar backup JSON** e confira a prévia antes de substituir o perfil. Não limpe os dados do navegador durante a recuperação.

## Quais são os limites?

O app depende do que você registra. Não há leitura automática da sua conta, datas oficiais sincronizadas ou sincronização entre dispositivos. No site, o perfil fica no navegador do aparelho: abrir em outro dispositivo ou limpar os dados do site começa um perfil vazio. No Safari do iPhone, os dados de um site podem ser apagados depois de dias sem visita; mantenha o backup JSON. O funcionamento no celular e os alarmes do calendário dependem do navegador e do aplicativo de agenda. Exporte um evento de teste antes de depender do lembrete.
