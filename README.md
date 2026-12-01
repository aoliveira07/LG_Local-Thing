# LG_Local-Thing

Home Assistant Add-on Repository mantido por **Smart House**, derivado do
[ReThink](https://github.com/anszom/rethink).

## Versão 1.5.0 — nomes e IDs sincronizados

Ao editar o nome pelo painel LG Local Thing, o ID também acompanha o nome:
**Living esquerda → `climate.living_esquerda`**. Sensores e controles auxiliares
recebem o mesmo prefixo, mantendo o sufixo da função. Espaços viram `_`,
acentos são removidos e as letras ficam minúsculas.

A atualização aplica a regra aos nomes já cadastrados assim que os aparelhos
publicam seu MQTT Discovery. A sincronização usa o registro do HA, sem excluir
entidades nem mudar os `unique_id` físicos, tópicos MQTT ou cômodos. Se o HA
estiver indisponível, tenta novamente a cada 30 segundos. Aparelhos desconectados
serão sincronizados quando voltarem e publicarem suas entidades.

**Revise automações, scripts e cartões que usam os IDs antigos.** Referências
textuais não são reescritas pelo add-on. O nome definido neste painel é a fonte
dos IDs; mudanças manuais no ID pelo HA serão reconciliadas novamente.

Novos nomes que colidem com outro aparelho são recusados. Nomes duplicados
herdados recebem sufixos numéricos determinísticos. Se o ID desejado já pertence
a outra entidade do HA, ela não é alterada: o ID antigo fica mantido e o log
mostra o conflito. Renomeie o aparelho ou libere o ID para concluir a sincronização.

Atualize para **1.5.0**, sem desinstalar, e reabra a interface web. A construção
da imagem ocorre no Supervisor durante a atualização. Testes automatizados
cobrem migração, renomeação, conflitos e novas tentativas; a validação na sua
instalação real ainda precisa ser feita após instalar.

## Histórico: versão 1.4.0 — comandos CST capturados pelo LG ThinQ

O AMNW24GTBA0 (`CST_570004_WW`) recebe comandos baseados na sessão de capturas
do aplicativo LG de 15/09/2026. Os demais modelos mantêm seus drivers.

- Ligar/desligar mantém o comando dedicado de alimentação já testado no aparelho.
- Modos: refrigerar, desumidificar, ventilar, aquecer e automático.
- Ventilação: **1, 2, 4, 6, Força e auto**. Força é aceito em refrigeração com
  o aparelho ligado e solicita **18 °C**, conforme o comando capturado.
- Aletas em conjunto: **Padr. e posições 1–6**, além de Circular ligado/desligado.
  Não são criados controles individuais nem oscilação horizontal para este modelo.
- Uma nova entidade **Fluxo de ar** oferece Desligado, Circular, Fluxo de ar
  indireto, Fluxo de ar direto, Modo Smart, Modo de atualização e Agitar,
  conforme os campos informados pelo aparelho. Ela usa
  [MQTT Select](https://www.home-assistant.io/integrations/select.mqtt/).
- O monitor interpreta os campos de aletas e fluxo conforme o modelo CST.

O estado publicado aguarda a resposta do aparelho. O firmware pode alterar
temperatura e ventilação ao ativar um fluxo: na captura de Modo de atualização,
ele passou de 20 °C/auto para 19 °C/6. Essa alteração não é imposta pelo driver.
Ao trocar de modo pelo HA, é mantida a temperatura atual; a memória de temperatura
por modo do aplicativo LG não é reproduzida.

A faixa de 18–30 °C é herdada; as capturas cobrem 18, 19, 20, 22 e 23 °C.
Recursos opcionais herdados, como Jet e temporizadores, não fazem parte desta
validação. Desligar Circular e Agitar foi capturado; desligar os demais fluxos
usa o valor zero do respectivo campo e ainda requer conferência física.

Após atualizar o add-on, os novos controles aparecem no dispositivo MQTT quando
o aparelho informa os campos correspondentes. Os identificadores existentes
são preservados. Não é necessário cadastrar novamente o aparelho no ThinQ.

Os testes reproduzem os **31 comandos de referência byte a byte**, incluindo
CRC, e verificam as respostas capturadas. Isso valida a geração dos pacotes;
a versão atualizada ainda deve ser conferida no equipamento pelo HA.
Veja [escopo e testes da 1.4.0](docs/TESTING-1.4.0.md).

## Comparação de comandos HA / LG

O monitor identifica **Home Assistant**, **LG ThinQ**, **Diagnóstico manual** e
**Serviço local** como origens das mensagens enviadas. As recebidas mostram
**Aparelho** ou **Simulação de recebimento**. A origem LG inclui consultas da
nuvem, não apenas comandos iniciados no aplicativo.

Em **Monitorar → Comparar HA, LG e resposta do aparelho**, os últimos comandos
de cada origem e o estado observado aparecem em resumos de campos conhecidos.
O resumo confere o CRC do pacote TLV; não interpreta quadros desconhecidos.
Não é uma validação automática de execução: o bridge encaminha estados à LG,
portanto o estado exibido no ThinQ também pode ser um reflexo desses mesmos dados.
Confira o retorno do aparelho e seu comportamento físico.

### Preparar o bridge e comparar

1. Pelo painel dentro do Home Assistant, use **Entrar na conta LG** e conclua o login.
2. No aparelho a testar, abra as opções avançadas e use **Ativar bridge**.
3. Se não existir cadastro local salvo do bridge, será pedido consentimento
   para remover e cadastrar novamente **esse dispositivo** na conta LG. Isso
   pode afetar nome, cômodo e rotinas do ThinQ. Cancelar não faz o cadastro.
   O login sozinho não cadastra aparelhos. Esta versão não elimina a necessidade
   de provisionamento com a nuvem na primeira ativação.
4. Confira se o aparelho aparece disponível no aplicativo LG ThinQ. Se ocorrer
   erro no pareamento ou DNS, interrompa e analise os logs antes de alterar
   o DNS da instalação, que também atende os demais aparelhos.
5. Abra Monitorar, expanda a comparação e limpe as mensagens. Faça uma ação
   pelo aplicativo LG, anote o horário e confira o retorno físico e os pacotes.
6. Retorne ao mesmo estado inicial e execute a mesma ação pelo HA. Compare os
   campos conhecidos; cabeçalhos, CRC e campos adicionais podem diferir.
7. Teste uma função por vez. Os resumos mostram campos presentes no último
   pacote interpretado, não correlacionam automaticamente comando/resposta.

Os comandos do HA continuam locais; o bridge acrescenta tráfego LG como referência.
Ele permite testes sem registrar comandos arbitrários no driver. O botão
**Desativar bridge** mantém o comportamento de apagar o estado local desse bridge;
uma ativação futura pode exigir novo cadastro e sua confirmação. Sair da conta
encerra as conexões LG. Não compartilhe credenciais, URLs de retorno do login,
certificados ou arquivos de estado.

## Painel, monitoramento e cômodos

Atualização disponível para teste em instalação real. Inclui o painel escuro
Smart House, ícone LG e configuração de nome e cômodo no mesmo formulário.

- **Primeiro cadastro:** o aparelho aparece como “Novo aparelho LG”. Clique em
  **Configurar aparelho**, informe o nome e escolha um cômodo existente ou
  **Criar novo cômodo**. Também é possível deixar o cômodo para depois.
- **Depois do cadastro:** use **Editar**. Alterar o nome atualiza os IDs
  das entidades; revise referências aos IDs antigos nas automações e cartões.
- O cômodo é uma área real do Home Assistant. O add-on associa o dispositivo
  MQTT a essa área; entidades sem área própria herdam a área do dispositivo.
  Uma área definida individualmente em uma entidade não é sobrescrita.
- Abra **Interface Web pelo Home Assistant** para usar os cômodos. O acesso
  direto pela porta da LAN não autoriza operações no registro do HA.
- A associação aguarda o dispositivo aparecer no MQTT Discovery. Enquanto
  isso, o painel mostra a pendência e o serviço tenta novamente a cada 30 s.
  Se persistir, confira a integração MQTT e a compatibilidade do modelo.
- Se os cômodos não carregarem, é possível salvar somente o nome e tentar
  novamente depois. Renomear sem escolher um cômodo mantém a associação atual.

Para atualizar, procure atualizações na loja de aplicativos/complementos,
abra **LG Local Thing** e instale **1.5.0**. Aguarde a construção e inicialização,
então reabra a Interface Web. Os dados em `/data/` são mantidos; não desinstale
o add-on para atualizar. Esta versão habilita `homeassistant_api` para gerenciar
áreas usando a autorização interna do Supervisor, sem pedir token ao usuário.

A compilação e os testes específicos de nomes/cômodos passaram. O build Docker
e o comportamento com HA/aparelhos reais precisam ser conferidos na instalação.
Veja [validação da 1.1.0](docs/TESTING-1.1.0.md). O PDF abaixo documenta a
implantação da 1.0.0; o novo fluxo de cômodos está descrito nesta seção.

### Monitoramento e uso no celular

Use **Monitorar** para ver as mensagens do aparelho e **Voltar aos aparelhos**
para retornar ao painel dentro do Home Assistant. A tela segue o mesmo tema
Smart House. Os comandos de diagnóstico ficam recolhidos em opções avançadas.

A lista de aparelhos tem rolagem vertical conforme necessário. No monitor,
**Rolagem automática** acompanha novas mensagens; desmarque para ler o histórico
sem avançar para o fim. **Limpar mensagens** limpa somente a exibição local.
São mantidas as últimas 500 mensagens. O painel e o monitor foram exercitados
em navegador com larguras de 320, 390, 768 e 1440 px, sem rolagem horizontal.

## 📘 Manual de implantação

Para instalar o projeto em um novo cliente, use o manual completo:

**[Baixar / abrir o Manual de Implantação LG_Local-Thing 1.0.0 (PDF)](docs/Manual_Implantacao_LG_Local-Thing_1.0.0_COMPLETO.pdf)**

## Implantação passo a passo

Siga a ordem abaixo. O provisionamento dos aparelhos acontece somente depois
de MQTT e DNS estarem funcionando.

1. Instalar o LG Local Thing.
2. Instalar o Mosquitto e criar o usuário MQTT.
3. Conectar o Home Assistant e o LG Local Thing ao MQTT.
4. Instalar o AdGuard Home e criar as reescritas DNS.
5. Configurar o DNS da LAN no roteador e testar.
6. Preparar a ferramenta de provisionamento no Windows.
7. Provisionar e conferir um aparelho por vez.

Os nomes dos menus podem aparecer como **Aplicativos**, **Apps** ou
**Complementos**, conforme a versão do Home Assistant.

### 1. Instalar o LG Local Thing

No Home Assistant, abra **Configurações → Aplicativos/Complementos → Loja**.
No menu de repositórios, adicione:

```text
https://github.com/aoliveira07/LG_Local-Thing
```

Instale **LG Local Thing**. Antes de iniciar o serviço, conclua as etapas
de MQTT abaixo.

### 2. Preparar o servidor MQTT e as credenciais

MQTT é o canal de comunicação entre o LG Local Thing e o Home Assistant.
O **Mosquitto broker** é o servidor que recebe e encaminha as mensagens.

1. Na loja do Home Assistant, instale **Mosquitto broker**.
2. Ative **Iniciar na inicialização**, inicie o Mosquitto e confira seus logs.
3. Abra **Configurações → Pessoas → Usuários**. Se a aba não aparecer,
   habilite o **Modo avançado** no seu perfil.
4. Crie um usuário dedicado, por exemplo `lg_mqtt`, com uma senha própria.
   Ele não precisa ser administrador. Guarde o nome de usuário e a senha:
   eles serão usados na próxima etapa.
5. Não use `homeassistant` nem `addons` como nome: são reservados.

Para esse método, o usuário é criado no **Home Assistant**, não na lista
`logins` do Mosquitto. O broker não aceita autenticação anônima.

Referência: [documentação do Mosquitto para Home Assistant](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md).

### 3. Configurar MQTT no Home Assistant e no LG Local Thing

#### 3.1. Integração MQTT do Home Assistant

Abra **Configurações → Dispositivos e serviços** e configure a integração
**MQTT** descoberta. Se ela não aparecer, use **Adicionar integração → MQTT**.

Na configuração manual com o Mosquitto instalado no mesmo Home Assistant,
use o broker `core-mosquitto`, porta `1883` e o usuário e a senha criados
acima. Se a integração descoberta já preencher os dados internos, mantenha-os.
Conclua a configuração com a descoberta MQTT habilitada.

#### 3.2. Opções do LG Local Thing

Abra **LG Local Thing → Configuração** e preencha estes campos na interface:

| Campo | Valor / orientação |
|---|---|
| `hostname` | Manter `rethink.lgthinq.com` |
| `mqtt_url` | `mqtt://localhost:1883`, quando o Mosquitto estiver no mesmo HA e sua porta 1883 estiver publicada |
| `mqtt_user` | O nome do usuário criado, por exemplo `lg_mqtt` |
| `mqtt_pass` | A senha desse usuário |
| `discovery_prefix` | Manter `homeassistant` |
| `rethink_prefix` | Manter `rethink` |

O LG Local Thing usa rede do host nesta distribuição. Se o broker estiver em
outra máquina, use `mqtt://IP_DO_BROKER:1883`, substituindo
`IP_DO_BROKER` pelo endereço real. Não copie esse marcador literalmente.

Salve, inicie o LG Local Thing e habilite a inicialização automática.
Se já estava iniciado, reinicie-o depois de salvar.

**Antes de avançar:** procure `HA mqtt connection established` nos logs
do LG Local Thing. Se houver falha de autenticação, confira usuário e senha.
Se houver recusa de conexão, confira se o Mosquitto está iniciado, seu endereço
e a porta publicada.

Não use as portas `1885` ou `8885` como porta do Mosquitto:
elas pertencem à comunicação dos aparelhos com o LG Local Thing.

### 4. Instalar e configurar o AdGuard Home

O AdGuard Home fornecerá o DNS local: ao consultar os nomes da LG, os
aparelhos serão direcionados para o servidor desta instalação.

1. Antes de instalar, configure IP estático e DNS externo no próprio
   Home Assistant, em **Configurações → Sistema → Rede**. Anote o IP do HA,
   a máscara e o gateway corretos da rede.
2. Instale **AdGuard Home** pela loja, ative a inicialização automática,
   inicie e confira os logs. Abra **Interface Web**.
3. Em **Filtros → Reescritas DNS** (*DNS rewrites*), adicione:

| Domínio | Endereço de resposta |
|---|---|
| `common.lgthinq.com` | IP do Home Assistant que executa o LG Local Thing |
| `rethink.lgthinq.com` | O mesmo IP |

Use o IP real da instalação. Não use o endereço temporário do aparelho.
Mantenha TTL não zero. Confirme que o serviço DNS atende na porta 53.

O add-on AdGuard recomenda IP estático configurado no HA; somente uma
reserva DHCP no roteador não substitui essa configuração.

Referências: [AdGuard Home no HA](https://github.com/hassio-addons/addon-adguard-home/blob/main/adguard/DOCS.md)
e [redirecionamento no ReThink](https://github.com/anszom/rethink/wiki/Installing-rethink%E2%80%90cloud).

### 5. Configurar LAN / DHCP / DNS no roteador

**Criar as reescritas no AdGuard não basta.** Os aparelhos precisam consultar
esse servidor DNS. O roteador normalmente informa qual DNS usar quando
entrega um endereço IP por DHCP.

Abra a administração do roteador e procure **LAN → DHCP Server → DNS**,
ou o menu equivalente do fabricante. O campo relevante é o DNS entregue
aos clientes da LAN. Alterar somente o DNS da conexão WAN pode não produzir
esse resultado.

#### UniFi Controller / UniFi Network

No UniFi Network, abra **Settings → Networks → selecione a rede dos
aparelhos LG → DHCP Service Management → DNS Server**. Os nomes e a
posição dos campos variam conforme a versão.

![UniFi Controller: Auto DNS Server desmarcado e campo IPv4 Address para o DNS](docs/images/unifi-lan-dns.png)

A captura acima mostra a seção usada nesta implantação. **Auto DNS Server**
já está desmarcado, mas ainda falta preencher o endereço do DNS.

1. Mantenha **Auto Default Gateway** na configuração atual. Esse campo
   não é o DNS.
2. Desmarque **Auto DNS Server**.
3. Em **IPv4 Address**, digite o IP fixo do Home Assistant onde o
   AdGuard Home está atendendo.
4. Clique em **Add** e confirme que o endereço entrou na lista.
5. Salve/aplique as alterações da rede.
6. Reconecte o notebook e renove a conexão dos aparelhos para receberem
   a configuração DHCP atualizada. Execute os testes abaixo.

**Não copie o DHCP Range Start/Stop da captura.** Preserve a faixa de
endereços planejada para a instalação; o IP estático do HA deve estar
protegido contra atribuição a outro cliente.

Não adicione DNS público à lista: os clientes podem usá-lo e ignorar as
reescritas do AdGuard. Para redundância, outro servidor DNS local precisa
ter as mesmas reescritas.

Se os aparelhos usam uma VLAN/SSID IoT, configure a rede correspondente
e permita o acesso dela ao AdGuard na porta 53 (UDP/TCP), além das portas
do LG Local Thing. Se o UniFi gerencia somente os access points e o DHCP
é fornecido por outro roteador, ajuste o DNS nesse roteador.

Referência: [Ubiquiti — DNS da rede via DHCP](https://help.ui.com/hc/en-us/articles/15179064940439-UniFi-DNS-Records-and-Local-Hostnames).

```mermaid
flowchart LR
    A[Aparelho LG] -->|Recebe IP e DNS por DHCP| R[Roteador LAN]
    A -->|Consulta nomes LG| D[AdGuard Home]
    D -->|Responde com IP do HA| A
    A -->|Conecta ao servidor local| L[LG Local Thing]
    L --> M[Mosquitto]
    M --> H[Home Assistant]
```

Depois de salvar, reconecte o notebook ao Wi-Fi da instalação. Se a rede
também anunciar DNS por IPv6, confira se ele não contorna o AdGuard.

#### Testar antes de provisionar

No PowerShell, ainda conectado à rede normal da instalação:

```powershell
$HA_IP = Read-Host "Digite o IP do Home Assistant / AdGuard"

# Testa diretamente as reescritas do AdGuard
nslookup common.lgthinq.com $HA_IP
nslookup rethink.lgthinq.com $HA_IP

# Testa o DNS que o notebook recebeu da rede
ipconfig /all
nslookup common.lgthinq.com
nslookup rethink.lgthinq.com
```

**Resultado esperado:** as duas consultas retornam o IP do HA.
Se a consulta direta funcionar e a consulta normal falhar, revise o DNS
distribuído pelo DHCP. Confira também o **Registro de consultas** do AdGuard.

Se o roteador não permitir configurar DNS da LAN, identifique seu modelo
antes de prosseguir; a alternativa depende da rede.

### 6. Preparar a ferramenta no notebook Windows

Faça esta etapa conectado à internet, **antes** de entrar no Wi-Fi temporário
do aparelho.

Instale [Git para Windows](https://git-scm.com/download/win) e
[Node.js](https://nodejs.org/en/download), incluindo npm. Feche e abra o
PowerShell após a instalação.

Verifique:

```powershell
git --version
node --version
npm.cmd --version
```

Prepare uma cópia exclusiva do upstream no commit congelado:

```powershell
$ProvisionRoot = Join-Path $env:USERPROFILE "SmartHouse"
New-Item -ItemType Directory -Force -Path $ProvisionRoot | Out-Null
Set-Location $ProvisionRoot

# Execute o clone somente se esta pasta ainda nao existir.
git clone https://github.com/anszom/rethink.git rethink
Set-Location .\rethink

git checkout --detach 8f6d19ec9939f5f785bb1def3810540730e31bce
git rev-parse HEAD

npm.cmd ci
npx.cmd --no-install tsx --version
```

O hash exibido deve ser `8f6d19ec9939f5f785bb1def3810540730e31bce`.
Se um comando falhar, resolva antes de avançar. Se a pasta já existir,
confira seu conteúdo e entre nela; não a apague nem descarte alterações.

A ferramenta usada é o `rethink-setup.ts` original. Não é necessário iniciar
outro servidor ReThink no notebook: o servidor já está no HA.
O teste do `tsx` confirma que o executável está instalado antes de perder
o acesso à internet ao conectar ao aparelho.

### 7. Provisionar cada aparelho, um por vez

Para cada aparelho:

1. Ative o modo de configuração Wi-Fi seguindo o manual do modelo.
   A combinação de botões e a senha do ponto de acesso variam por modelo.
2. Conecte o notebook ao Wi-Fi temporário desse aparelho. É normal essa
   rede não ter internet.
3. Execute o bloco abaixo no PowerShell. Informe o SSID e a senha da
   **rede de destino da instalação**, não os dados do Wi-Fi temporário.
   Use a faixa e o tipo de segurança suportados pelo modelo.
4. Aguarde o término. Reconecte o notebook à rede da instalação e confira
   o aparelho no painel do LG Local Thing e na integração MQTT do HA.
5. Somente então passe ao próximo aparelho.

#### Comando a executar novamente para cada equipamento

```powershell
Set-Location "$env:USERPROFILE\SmartHouse\rethink"

$WIFI_SSID = Read-Host "SSID da rede da instalacao"
$WifiSecret = Read-Host "Senha dessa rede Wi-Fi" -AsSecureString
$WifiPointer = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($WifiSecret)

try {
    $WIFI_PASS = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($WifiPointer)
    npx.cmd --no-install tsx .\rethink-setup.ts 192.168.120.254 "$WIFI_SSID" "$WIFI_PASS"
}
finally {
    [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($WifiPointer)
    Remove-Variable WIFI_PASS, WifiSecret, WifiPointer -ErrorAction SilentlyContinue
}
```

O endereço `192.168.120.254` é o endereço usual do **aparelho no modo
de provisionamento**, não o IP do HA. Se não houver conexão, confira se
o notebook está no Wi-Fi do aparelho e se o modelo usa esse endereço.

| Ciclo | Procedimento |
|---|---|
| Primeiro aparelho | Conectar ao Wi-Fi dele, executar o bloco, validar |
| Segundo aparelho | Ativar o modo Wi-Fi dele, trocar a rede do notebook, repetir o bloco, validar |
| Demais aparelhos | Repetir o mesmo ciclo individualmente |

O comando não recebe modelo nem nome de cômodo. Não existem comandos
diferentes por ar-condicionado, lavadora ou outro tipo nessa ferramenta.
A compatibilidade e a ativação do modo Wi-Fi devem ser verificadas para
cada modelo no [upstream congelado](https://github.com/anszom/rethink/tree/8f6d19ec9939f5f785bb1def3810540730e31bce).

A entrada de senha fica oculta, mas a ferramenta original recebe a senha como
argumento do processo. Execute apenas no notebook autorizado e não compartilhe
logs de provisionamento sem revisar dados sensíveis.

### 8. Conferir a implantação

- Mosquitto iniciado e integração MQTT configurada.
- LG Local Thing conectado ao broker.
- Nomes LG resolvidos para o IP do HA pelo DNS da rede.
- Aparelho visível no painel após o provisionamento.
- Dispositivo e entidades esperados disponíveis no MQTT do Home Assistant.
- Comando enviado pelo HA e estado de retorno conferidos no aparelho.
- Cada aparelho identificado individualmente antes de provisionar o próximo.

## Fontes do procedimento

- [Mosquitto broker — documentação oficial do add-on](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md).
- [AdGuard Home — documentação do add-on](https://github.com/hassio-addons/addon-adguard-home/blob/main/adguard/DOCS.md).
- [AdGuard Home — configuração de clientes e roteador](https://adguard-dns.io/kb/adguard-home/getting-started/).
- [ReThink — instalação e DNS](https://github.com/anszom/rethink/wiki/Installing-rethink%E2%80%90cloud).
- [Ferramenta de provisionamento no commit congelado](https://github.com/anszom/rethink/blob/8f6d19ec9939f5f785bb1def3810540730e31bce/rethink-setup.ts).

## Versão 1.0.0

A **1.0.0 é a primeira versão pública do LG_Local-Thing**. A base funcional foi
homologada originalmente como build interna **1.0.8-local.3**, exportada da
instalação Home Assistant e posteriormente validada em uma segunda instalação
Home Assistant OS com MQTT, AdGuard Home, DNS local e múltiplos aparelhos LG.

Na publicação 1.0.0, os seis arquivos funcionais preservados foram conferidos por SHA256 contra
os valores fornecidos na homologação, sem alteração de conteúdo.

## Origem e modificações

- Upstream: https://github.com/anszom/rethink
- Commit upstream congelado: `8f6d19ec9939f5f785bb1def3810540730e31bce`.
- Autoria do projeto original: autores e colaboradores do ReThink.
- Manutenção desta distribuição: **Smart House**.

A base interna inclui inicialização com opções do Home Assistant e
customizações locais em `cloud/homeassistant.ts`, `management/index.ts`,
`html/panel.js` e `util/friendly-names.ts`, relacionadas à integração
Home Assistant/MQTT, ao painel de gerenciamento e aos nomes amigáveis
persistentes. A versão 1.0.0 desses arquivos é proveniente do pacote homologado.

Na primeira distribuição pública (1.0.0):
- Os arquivos do add-on foram organizados em `lg_local_thing/`.
- Somente `name`, `version`, `slug` e `url` foram alterados no
  `config.yaml` homologado.
- Foram adicionados os metadados do repositório, esta documentação,
  o changelog, as exclusões do Git e a licença do upstream.
- `Dockerfile`, `run.sh` e os quatro overrides foram preservados
  byte a byte.

Na 1.1.0, os overrides de painel, gerenciamento, nomes e descoberta MQTT
foram atualizados e o Dockerfile passou a copiar os novos recursos. Os hashes
desses arquivos mudaram; a homologação byte a byte acima é histórica da 1.0.0.
O commit upstream, `run.sh`, as opções MQTT, as portas e o hostname foram mantidos.

## Estrutura

- `repository.yaml`: identificação do repositório de add-ons.
- `lg_local_thing/config.yaml`: configuração pública do add-on.
- `lg_local_thing/Dockerfile`: construção com o commit upstream congelado.
- `lg_local_thing/run.sh`: inicialização homologada.
- `lg_local_thing/overrides/`: customizações do painel, nomes, MQTT e integração com áreas do HA.
- `docs/`: documentação de implantação.
- `CHANGELOG.md`: histórico da distribuição pública.
- `COPYING`: licença GNU GPL v2 integral do upstream.
- `.gitignore`: exclusões de segredos, dados de execução e backups.

## Dados locais

As credenciais MQTT devem ser configuradas nas opções do add-on no
Home Assistant. Os valores padrão de usuário e senha permanecem vazios.

Chaves privadas, certificados, credenciais MQTT ou Wi-Fi, tokens, backups
e dados específicos de cliente não fazem parte desta distribuição.
Arquivos de execução como `options.json`, `config.json`,
`friendly-names.json` e o diretório `state/` não devem ser versionados.

As referências a caminhos em `/data/` nos scripts são necessárias ao
funcionamento; os arquivos de dados e segredos desses caminhos não estão
incluídos no repositório.

## Licença

Este projeto preserva a **GNU General Public License, versão 2 (GPL v2)**,
utilizada pelo ReThink. O texto integral em [COPYING](COPYING) foi obtido
do upstream no commit congelado indicado acima.

Os créditos e avisos de autoria e licença do ReThink e de seus
colaboradores são preservados. Esta distribuição é derivada do ReThink.

O símbolo LG incluído no add-on e no painel identifica os aparelhos compatíveis.
Fonte: [LG symbol — Wikimedia Commons](https://commons.wikimedia.org/wiki/File:LG_symbol.svg),
autoria LG Corporation, classificado na fonte como PD-textlogo. LG é marca de
seu titular; este projeto independente é mantido por Smart House.

## Repositório

https://github.com/aoliveira07/LG_Local-Thing
