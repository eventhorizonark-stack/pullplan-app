> [!WARNING]
> **Antes de cada atualização, faça um novo backup do seu planejamento.** Isso vale para o HTML, o ZIP e o atualizador do Windows.
>
> Na versão que você usa hoje, abra **Configurações e backup → Exportar backup JSON**. Confira se o arquivo `.json` foi baixado e guarde-o em uma pasta separada. Só então feche as abas do PullPlan e atualize.
>
> O HTML portátil precisa ser atualizado manualmente. Substitua o `PullPlan.html` na mesma pasta, mantenha o nome do arquivo e reabra no mesmo navegador e perfil.

## O que mudou

- Compare os cenários de 50/50 nos cartões de personagem do Star Rail. O cálculo inclui o cone quando ele faz parte da meta. As barras e os seletores ficam alinhados mesmo quando o texto da previsão ocupa duas linhas.
- Simule os gastos da rota sem alterar o saldo e salve uma imagem do plano em PNG.
- Ajuste o enquadramento dos retratos no painel, na rota e no dossiê.
- Corrigimos o travamento ao salvar GIFs e importar backups com imagens em navegadores que recusam imagens em formato binário no IndexedDB. A correção vale também para o desfazer.

Guarde o backup JSON com imagens da versão anterior. Se precisar voltar para a [0.3.8](https://github.com/eventhorizonark-stack/pullplan-app/releases/tag/v0.3.8), use essa cópia. A versão antiga pode recusar backups com os novos ajustes de enquadramento.

[Abrir o PullPlan no navegador](https://eventhorizonark-stack.github.io/pullplan-app/downloads/PullPlan.html#dashboard)

Desenvolvi o PullPlan com ajuda de IA. Ainda pode haver erros nas regras e nos cálculos. Confira os dados no jogo antes de gastar.

## Qual arquivo baixar?

- **PullPlan-Windows.exe** para Windows x64. Se já usa o aplicativo, exporte o backup JSON, feche as abas, escolha **Sim** e selecione o seu **PullPlan.html**. Guarde o executável para consultar novas versões.
- **PullPlan-PC.zip** para uso portátil. Extraia e abra **PullPlan.html** no navegador. Se o Windows bloquear o executável sem assinatura, use esta opção.
- **PullPlan.html** se preferir o arquivo único. Preserve o nome do arquivo, o navegador, o perfil e a pasta ao atualizar.

[Guia do PullPlan](https://github.com/eventhorizonark-stack/pullplan-app#readme) · [Sugerir melhorias ou relatar um erro](https://github.com/eventhorizonark-stack/pullplan-app/issues/new/choose)

## Conferir os arquivos

SHA-256 de cada anexo

```text
35e1d84d94ffd6e0ff9d4b243ae96ca55a1041bb494384b1d98b06926f5fb961  PullPlan-PC.zip
9aa888de285b55ae524a258fc9768105791cf0a6e10524cd8141dd29f838a366  PullPlan-Windows.exe
dbe1bd4156ebc0c8d1279c39da4b16fc685f41fd5e8dd5c0c5d00f887aeb0e56  PullPlan.html
```
