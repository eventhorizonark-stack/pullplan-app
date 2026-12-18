# Seus dados no PullPlan

O PullPlan guarda seus dados no navegador do aparelho. Não pede login no jogo nem lê sua conta. Você informa os saldos, as datas e os contadores. Não há cadastro no PullPlan, anúncios, rastreadores de uso ou envio automático de perfil para um servidor.

## Onde cada dado fica

| Dado | Local | Cuidados |
| --- | --- | --- |
| Perfil, metas, saldos, agenda planejada, lançamentos, conquistas e imagens | Banco local do navegador (IndexedDB) | Quem usa o mesmo perfil do navegador pode abrir esses dados |
| Perfil anterior à última importação | Mesmo banco local | A próxima importação substitui essa cópia, inclusive imagens antigas |
| Primeiro uso do perfil e último pedido de exportação completa | Armazenamento local do endereço | Essas datas servem ao lembrete e não confirmam que o download foi guardado |
| Arquivos do aplicativo instalado | Cache local gerenciado pelo navegador | O reparo busca arquivos do app na hospedagem e não envia o perfil |
| JSON e agenda .ics exportados | Pasta escolhida por você ou pelo navegador | Esses arquivos ficam fora do PullPlan e podem ser sincronizados por outros serviços do aparelho |

## Atualizador opcional do Windows

O executável salva o caminho do HTML em `%LOCALAPPDATA%\PullPlan\arquivo.txt`. Ao substituir uma versão, conserva `PullPlan.html.anterior` na mesma pasta do HTML. O perfil permanece no navegador. Para selecionar outro arquivo, feche o programa e renomeie apenas `arquivo.txt`.

Ao autorizar uma consulta, o executável solicita a versão pública no GitHub e pode baixar o HTML para conferir tamanho, SHA-256 informado pelo GitHub e versão. O GitHub recebe os dados técnicos usuais da conexão, como o IP. O aplicativo não envia seu perfil, caminho local, imagens ou saldo. Você confirma a troca antes da instalação. O executável em si não é atualizado automaticamente.

## Rede e compartilhamento

No site, o navegador solicita os arquivos ao GitHub Pages. O GitHub registra e armazena o endereço IP dos visitantes para fins de segurança, mesmo sem login ([política de privacidade do GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)). O planejamento continua no banco local do navegador e não é enviado ao GitHub. Ao abrir as fontes dos jogos, você acessa serviços externos. O pacote portátil incorpora os recursos da interface no próprio HTML.

Para mostrar o app a outra pessoa, envie o ZIP portátil, sem seu backup. O JSON pode conter nomes, notas, saldos e os originais das fotos ou GIFs, inclusive partes fora do recorte. O backup não tem senha. A opção **Exportar sem imagens** ainda inclui o restante do perfil. A agenda contém os dados dos banners selecionados e segue as regras do calendário em que você a importar.

## Sugestões e críticas

A digitação e a prévia são locais. O rascunho fica em memória e não entra no backup. Ao abrir o link preenchido, você envia ao GitHub a categoria, as respostas e a versão do aplicativo no endereço, que pode ficar no histórico do navegador. Textos longos precisam ser colados manualmente. O app não anexa dados do seu perfil. Você decide se publica com sua conta do GitHub. A mensagem publicada e o nome da conta são públicos. Use números de exemplo e nunca envie o arquivo de backup, UIDs ou credenciais.

## Transferir ou apagar

Para mudar de aparelho, exporte um backup completo. Abra **Configurações → Importar backup JSON** no destino, confira o conteúdo e confirme somente se quiser substituir o perfil. Verifique suas metas e imagens antes de apagar qualquer arquivo.

O perfil fica preso ao endereço e ao navegador: abrir o app por outro endereço (do arquivo baixado para o site, por exemplo), trocar de navegador ou de aparelho começa um perfil vazio. Para levar o planejamento, exporte um backup completo em um e importe no outro. No Safari do iPhone, os dados de um site podem ser apagados depois de dias sem visita, a menos que o app esteja na tela inicial: mantenha o backup JSON.

Para apagar o perfil local, feche as abas do PullPlan e use a opção de remover os dados desse endereço no navegador. Isso pode apagar também a cópia de recuperação, a disponibilidade offline e dados de outros aplicativos que compartilhem o endereço. Em arquivos locais, os controles variam entre navegadores. Remover o atalho da tela inicial pode deixar dados no navegador. Apague à parte as cópias em Downloads e os eventos que você importou em calendários.
